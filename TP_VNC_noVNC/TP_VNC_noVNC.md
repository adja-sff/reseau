<p align="center">
  <img src="images/logo-ucad.png" alt="Logo de l'Université Cheikh Anta Diop de Dakar" width="140">
</p>

<p align="center">
  <b>Université Cheikh Anta Diop de Dakar</b><br>
  École Supérieure Polytechnique<br>
  Département Génie Informatique (DGI)<br>
  Licence 3 Génie Logiciel et Systèmes d'Information (GLSI)<br>
  Services Réseaux Avancés
</p>

<h1 align="center">Rapport de TP : VNC et noVNC</h1>

<p align="center">
  Réalisé par : <b>Adja Soukeye Faye</b><br>
  Enseignant : Dr Keba GUEYE<br>
  Année universitaire : 2026-2027
</p>

---

# Partie I : TP VNC

**Objectif** : configurer un serveur VNC sur une machine Linux pour permettre une prise de contrôle distante sécurisée et efficace.

**Pré-requis** :

- Serveur VNC : une machine virtuelle Kali Linux (adresse `192.168.1.100`).
- Machine cliente : un PC Windows (adresse `192.168.1.125`).
- Accès administrateur sur le serveur.

## Partie 1 : Installation et configuration du serveur VNC

### 1. Mise à jour de la machine

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Installation du serveur VNC

```bash
sudo apt install -y tigervnc-standalone-server
```

Capture prise après l'installation : le paquet est déjà présent.

![Installation de TigerVNC](images/v1-02-installation-tigervnc.png)

### 3. Configuration de l'environnement de bureau

```bash
sudo apt install -y xfce4 xfce4-goodies dbus-x11
```

XFCE est déjà le bureau par défaut de Kali.

![Installation de XFCE](images/v1-03-installation-xfce.png)

### 4. Initialisation du serveur VNC

Le mot de passe VNC est défini avec `vncpasswd` :

```bash
vncpasswd ~/.config/tigervnc/passwd
```

![Définition du mot de passe VNC](images/v1-04-mot-de-passe-vnc.png)

### 5. Arrêt du serveur pour la configuration avancée

```bash
vncserver -kill :1
```

![Arrêt du serveur VNC](images/v1-05-arret-serveur.png)

### 6. Personnalisation du fichier de configuration

Avec cette version de TigerVNC, le fichier est dans `~/.config/tigervnc/` au lieu de `~/.vnc/`.

```bash
mkdir -p ~/.config/tigervnc
nano ~/.config/tigervnc/xstartup
chmod +x ~/.config/tigervnc/xstartup
```

![Création du fichier xstartup](images/v1-06-xstartup-creation.png)

Contenu du fichier `xstartup` :

```bash
cat ~/.config/tigervnc/xstartup
```

![Contenu du fichier xstartup](images/v1-06-xstartup-contenu.png)

### 7. Relance du serveur VNC

```bash
vncserver :1 -localhost yes -geometry 1280x800 -depth 24
vncserver -list
```

![Relance du serveur VNC](images/v1-07-relance-serveur.png)

Le serveur tourne sur l'affichage `:1`, soit le port 5901.

## Partie 2 : Connexion depuis une machine cliente

### 1. Installation du client VNC

TigerVNC Viewer a été installé sur le PC Windows.

### 2. Connexion au serveur VNC

Le serveur est arrêté (`vncserver -kill :1`), puis relancé pour accepter les connexions du réseau :

```bash
vncserver :1 -localhost no -geometry 1280x800 -depth 24
ss -tlnp | grep 5901
```

![Serveur VNC ouvert au réseau](images/v2-01-serveur-ouvert-reseau.png)

`0.0.0.0:5901` : le serveur accepte les connexions du réseau.

Dans TigerVNC Viewer, adresse saisie :

```
192.168.1.100:1
```

![Adresse saisie dans TigerVNC Viewer](images/v2-02-adresse-viewer.png)

On entre ensuite le mot de passe VNC.

### 3. Test de la connexion

Le bureau du serveur s'affiche sur le client. Dans un terminal du bureau distant :

```bash
echo $DISPLAY
```

Résultat : `:1.0`. On est bien sur l'affichage VNC `:1`.

![Bureau distant dans TigerVNC Viewer](images/v2-03-bureau-distant.png)

## Partie 3 : Sécurisation de la connexion VNC avec un tunnel SSH

### 1. Configuration du tunnel SSH

Sur le serveur, VNC est relancé pour n'accepter que les connexions locales :

```bash
vncserver -kill :1
vncserver :1 -localhost yes -geometry 1280x800 -depth 24
ss -tlnp | grep 5901
```

![Serveur VNC limité aux connexions locales](images/v3-01-serveur-local.png)

`127.0.0.1:5901` : seules les connexions locales sont acceptées.

Sur le client, dans PowerShell :

```powershell
ssh -L 5901:localhost:5901 adja@192.168.1.100
```

- `-L` : redirection de port locale.
- `5901` : port ouvert sur le client.
- `localhost:5901` : port VNC du serveur.

![Création du tunnel SSH](images/v3-02-tunnel-ssh.png)

### 2. Connexion au serveur VNC via le tunnel

Dans TigerVNC Viewer, adresse saisie :

```
localhost:1
```

`localhost:1` correspond au port 5901 du client, l'entrée du tunnel.

![Bureau distant obtenu par le tunnel SSH](images/v3-03-bureau-via-tunnel.png)

### 3. Vérification du chiffrement

Journaux SSH du serveur :

```bash
sudo journalctl -u ssh -n 20
```

La connexion SSH du client (`192.168.1.125`) apparaît. Le trafic VNC passe donc par SSH.

![Journaux du serveur SSH](images/v3-05-journal-ssh.png)

---

# Partie II : TP noVNC

**Objectif** : configurer un accès à un serveur VNC via noVNC, pour une prise de contrôle à distance sécurisée et accessible depuis un navigateur.

**Pré-requis** :

- Une machine Linux avec un environnement de bureau (Kali Linux).
- Accès administrateur.
- noVNC et un serveur VNC (TigerVNC).

## Étape 1 : Installation du serveur VNC et de noVNC

### 1. Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Installation du serveur VNC

TigerVNC est déjà installé (Partie I).

### 3. Installation de noVNC

```bash
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```

![Téléchargement de noVNC](images/n1-01-git-clone.png)

```bash
cd /opt/noVNC
ls
```

![Contenu du dossier noVNC](images/n1-02-dossier-novnc.png)

### 4. Installation de websockify

Sur Kali, websockify est installé avec `apt` au lieu de `pip` :

```bash
sudo apt install -y websockify
```

Capture prise après l'installation : le paquet est déjà présent.

![Installation de websockify](images/n1-03-websockify.png)

## Étape 2 : Configuration du serveur VNC

### 1. Lancer une session VNC

Si la session ne tourne pas déjà :

```bash
vncserver :1 -localhost yes -geometry 1280x800 -depth 24
```

### 2. Configurer le fichier xstartup

Fichier déjà configuré pour XFCE (Partie I, étape 6).

### 3. Redémarrer la session VNC

```bash
vncserver -kill :1
vncserver :1 -localhost yes -geometry 1280x800 -depth 24
```

## Étape 3 : Lancer noVNC et configurer le service web

### 1. Lancer websockify pour le tunneling

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5901
```

![Lancement de noVNC](images/n3-01-novnc-proxy.png)

### 2. Accéder à noVNC via le navigateur

Dans le navigateur du client :

```
http://192.168.1.100:6080/vnc.html
```

![Page d'accueil de noVNC](images/n3-02-page-novnc.png)

Après la saisie du mot de passe VNC, le bureau s'affiche dans le navigateur.

![Bureau distant dans le navigateur](images/n3-03-bureau-navigateur.png)

## Étape 5 : Sécuriser la connexion avec un tunnel SSH (optionnel)

### 1. Création du tunnel

Sur le client, dans PowerShell :

```powershell
ssh -L 6080:localhost:6080 adja@192.168.1.100
```

![Tunnel SSH pour noVNC](images/n5-01-tunnel-6080.png)

### 2. Accès via le tunnel

Dans le navigateur :

```
http://localhost:6080/vnc.html
```

![Bureau distant via le tunnel SSH](images/n5-02-bureau-localhost.png)

## Étape 6 : Tests et vérification

### 1. Connexion VNC

Le bureau est utilisable depuis le navigateur. Exemple : ouverture d'un terminal.

![Terminal ouvert dans le bureau distant via noVNC](images/n3-04-test-terminal.png)

### 2. Stabilité du service

Pour le démarrage automatique, deux services systemd ont été créés.

Service du serveur VNC :

```bash
cat /etc/systemd/system/vncserver-tp@.service
```

![Fichier du service VNC](images/n6-02-service-vnc.png)

Service noVNC :

```bash
cat /etc/systemd/system/novnc-tp.service
```

![Fichier du service noVNC](images/n6-03-service-novnc.png)

Activation :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver-tp@1.service
sudo systemctl enable --now novnc-tp.service
```

Redémarrage de la machine :

```bash
sudo reboot
```

Le bureau est ensuite accessible depuis le navigateur, sans aucune action sur le serveur.

![Accès noVNC après le redémarrage](images/n6-05-apres-redemarrage.png)

Vérification de l'état des services :

```bash
sudo systemctl restart vncserver-tp@1 novnc-tp
systemctl status vncserver-tp@1 novnc-tp --no-pager
```

![Statut des services](images/n6-04-statut-services.png)

Le service est `enabled` (démarrage automatique) et `active (running)`. On y voit `Xtigervnc` et `xfce4-session`.

La ligne `ExecStartPre ... FAILURE` est normale : il n'y avait aucune ancienne session à arrêter.

### 3. Questions de réflexion

**Quelle est l'utilité de websockify dans l'architecture de noVNC ?**

Un navigateur ne peut pas parler directement à un serveur VNC.

- Le navigateur utilise WebSocket.
- Le serveur VNC utilise RFB sur TCP.
- websockify fait la conversion entre les deux.
- Il fournit aussi la page web de noVNC.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

- noVNC fonctionne dans un navigateur. Un client standard est un logiciel à installer.
- noVNC utilise WebSocket. Un client standard utilise RFB directement.
- noVNC a besoin de websockify. Un client standard se connecte directement au serveur.

**Quels sont les avantages et inconvénients de l'utilisation de noVNC par rapport à une application VNC native ?**

Avantages :

- aucune installation sur le client ;
- fonctionne sur tout appareil avec un navigateur ;
- passe plus facilement les pare-feu.

Inconvénients :

- un peu moins fluide ;
- un composant de plus à installer : websockify ;
- sans HTTPS ni tunnel, les données ne sont pas chiffrées.

---

## Conclusion

noVNC permet de contrôler un bureau distant depuis un navigateur, sans logiciel client. Avec le serveur VNC et le tunnel SSH, l'accès est sécurisé et multiplateforme.
