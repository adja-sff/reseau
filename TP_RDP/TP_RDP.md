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

<h1 align="center">Rapport de TP : Remote Desktop Protocol (RDP)</h1>

<p align="center">
  Réalisé par : <b>Adja Soukeye Faye</b><br>
  Enseignant : Dr Keba GUEYE<br>
  Année universitaire : 2026-2027
</p>

---

## Objectif et pré-requis

**Objectif** : configurer et utiliser RDP pour accéder à un ordinateur à distance de manière sécurisée.

**Pré-requis** :

- Serveur RDP : une machine virtuelle Kali Linux avec xrdp (adresse `192.168.1.100`).
- Client RDP : un PC Windows 11 Famille (adresse `192.168.1.125`).
- Accès administrateur sur le serveur.

Le PC est sous Windows Famille, qui ne peut pas être serveur RDP. Le serveur RDP est donc xrdp sur Kali Linux.

## Partie 1 : Activer le bureau à distance sur le serveur

### 1. Vérification de la version de Windows

Paramètres > Système > Informations système :

![Version de Windows](images/r1-01-version-windows.png)

L'édition est Windows 11 Famille : elle ne peut pas servir de serveur RDP.

### 2. Activer le bureau à distance

Installation du serveur RDP xrdp sur Kali :

```bash
sudo apt install -y xrdp xorgxrdp
```

Capture prise après l'installation : les paquets sont déjà présents.

![Installation de xrdp](images/r1-02-installation-xrdp.png)

Activation et démarrage du service :

```bash
sudo systemctl enable --now xrdp
systemctl status xrdp --no-pager
```

![Activation de xrdp](images/r1-03-activation-xrdp.png)

Le service est `active (running)` et écoute sur le port 3389.

Adresse IP du serveur :

```bash
ip a
```

![Adresse IP du serveur](images/r1-04-adresse-ip.png)

L'adresse du serveur est `192.168.1.100`.

### 3. Configurer l'accès des utilisateurs

Création du compte autorisé à se connecter :

```bash
sudo adduser tprdp
```

![Création de l'utilisateur tprdp](images/r1-05-ajout-utilisateur.png)

Choix du bureau XFCE pour ce compte :

```bash
echo xfce4-session | sudo tee /home/tprdp/.xsession
sudo chown tprdp:tprdp /home/tprdp/.xsession
```

![Fichier .xsession de tprdp](images/r1-06-fichier-xsession.png)

### 4. Vérifier les paramètres du pare-feu

Vérification que le port RDP 3389 est ouvert :

```bash
sudo ss -tlnp | grep 3389
```

![Port 3389 ouvert](images/r1-07-port-3389.png)

xrdp écoute bien sur le port 3389.

## Partie 2 : Connexion au serveur RDP depuis un client Windows

### 1. Ouvrir l'outil Connexion Bureau à distance

Touches Windows + R, puis :

```
mstsc
```

### 2. Saisir les informations de connexion

Adresse du serveur dans le champ Ordinateur :

```
192.168.1.100
```

![Adresse du serveur dans mstsc](images/r2-01-adresse-serveur.png)

Connexion avec le compte autorisé `tprdp` (session Xorg) :

![Écran de connexion xrdp](images/r2-02-connexion-xrdp.png)

### 3. Gérer les options de connexion

Affichage : plein écran, qualité optimale (32 bits).

![Onglet Affichage](images/r2-03-option-affichage.png)

Ressources locales : imprimantes et presse-papiers partagés.

![Onglet Ressources locales](images/r2-04-option-ressources.png)

Expérience : connexion LAN (10 Mbits/s ou plus).

![Onglet Expérience](images/r2-05-option-experience.png)

### 4. Prendre le contrôle à distance

Dans un terminal du bureau distant :

```bash
echo $DISPLAY
hostname
whoami
```

![Bureau distant avec mstsc](images/r2-06-bureau-distant.png)

Résultats : `:10.0` (affichage créé par xrdp), `kali` et `tprdp`. On est bien sur le serveur, avec le compte `tprdp`.

## Partie 3 : Connexion au serveur RDP depuis un client Linux

### 1. Installer un client RDP

```bash
sudo apt install -y remmina remmina-plugin-rdp
```

### 2. Lancer Remmina et configurer la connexion

```bash
remmina
```

Nouvelle connexion :

- Protocole : RDP - Remote Desktop Protocol
- Serveur : `127.0.0.1`
- Nom d'utilisateur : `tprdp`

![Profil de connexion Remmina](images/r3-01-profil-remmina.png)

Remmina exige une connexion TLS. xrdp a dû recevoir le droit de lire sa clé privée :

```bash
sudo adduser xrdp ssl-cert
sudo systemctl restart xrdp
```

### 3. Tester la connexion

La connexion s'établit. Le bureau du serveur s'affiche dans Remmina.

![Bureau distant dans Remmina](images/r3-02-bureau-remmina.png)

Dans un terminal du bureau distant :

```bash
whoami
```

![Test dans Remmina](images/r3-03-test-remmina.png)

Résultat : `tprdp`.

## Partie 4 : Activation du service RDP sous VirtualBox

### 1. Configuration de la machine virtuelle

Configuration > Affichage > Bureau à distance :

- Activer le serveur : coché
- Port serveur : `3389`
- Méthode d'authentification : Aucune
- Connexions multiples : autorisées

![Configuration du bureau à distance dans VirtualBox](images/r4-01-configuration-virtualbox.png)

On valide, puis on démarre la machine virtuelle.

### 2. Test avec le client Bureau à distance de Windows

Ici, le serveur RDP est VirtualBox. On utilise donc l'adresse de la machine physique :

```
192.168.1.125
```

![Adresse de la machine physique dans mstsc](images/r4-02-adresse-machine-physique.png)

Le certificat est au nom de la VM (`KALI LINUX`) et créé par VirtualBox. On accepte la connexion.

![Avertissement de certificat](images/r4-03-certificat.png)

L'écran de la machine virtuelle s'affiche dans le client Bureau à distance.

![Écran de la machine virtuelle via RDP](images/r4-04-ecran-vm.png)

---

## Conclusion

RDP permet de prendre le contrôle d'un bureau à distance depuis un client Windows (mstsc) ou Linux (Remmina). Sans Windows Pro, xrdp et VirtualBox permettent aussi de fournir un serveur RDP.
