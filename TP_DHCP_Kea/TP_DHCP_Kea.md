<p align="center">
  <b>Université Cheikh Anta Diop de Dakar</b><br>
  École Supérieure Polytechnique<br>
  Département Génie Informatique (DGI)<br>
  Licence 3 Génie Logiciel et Systèmes d'Information (GLSI)<br>
  Services Réseaux Avancés
</p>

<h1 align="center">Rapport de TP : serveur DHCP avec Kea et MariaDB</h1>

<p align="center">
  Réalisé par : <b>Adja Soukeye Faye</b><br>
  Enseignant : Dr Keba GUEYE<br>
  Année universitaire : 2026-2027
</p>

---

## Objectif

Mettre en place un serveur DHCP avec ISC Kea, puis stocker ses baux dans une base MySQL (MariaDB).

Travail demandé :

- installer kea-dhcp4-server et configurer un subnet avec un pool d'adresses et une réservation par adresse MAC ;
- valider la syntaxe avec `kea-dhcp4 -t`, puis redémarrer le service ;
- depuis un poste client, demander une adresse et observer le cycle DORA avec Wireshark ;
- vérifier que le poste réservé reçoit toujours l'adresse fixée ;
- basculer le backend vers MySQL (`kea-admin db-init`) et lire les baux actifs via l'API REST (`lease4-get-all`).

Machines utilisées :

- serveur : Kali Linux, interface `eth0`, adresse `192.168.10.1/24` ;
- client : Ubuntu, interface `enp0s3`, MAC `08:00:27:75:1e:22` ;
- les deux VM sont reliées par le réseau interne VirtualBox « LAN-DHCP ».

## 1. Installation et configuration du subnet

### 1.1 Installation des paquets

```bash
apt update
apt install -y kea-dhcp4-server kea-admin mariadb-server
```

![Figure 1 : mise à jour des dépôts et installation de Kea, kea-admin et MariaDB](images/fig01.png)

*Figure 1 : mise à jour des dépôts et installation de Kea, kea-admin et MariaDB*

Les paquets étaient déjà à jour : Kea 3.0.4 et MariaDB 11.8.9.

### 1.2 Adresse du serveur et fichier de configuration

Le serveur doit avoir une adresse dans le réseau qu'il distribue. Le fichier d'exemple est ensuite vidé pour y coller la configuration.

```bash
ip addr add 192.168.10.1/24 dev eth0
cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak > /etc/kea/kea-dhcp4.conf
nano /etc/kea/kea-dhcp4.conf
```

![Figure 2 : adresse fixe du serveur et ouverture du fichier de configuration](images/fig02.png)

*Figure 2 : adresse fixe du serveur et ouverture du fichier de configuration*

### 1.3 Subnet et pool d'adresses

Configuration donnée par le professeur. Seule l'interface change : `enp0s3` devient `eth0`, le nom de la carte sur Kali.

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "eth0" ]
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [
          { "pool": "192.168.10.100 - 192.168.10.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "glsi.local" }
        ]
      }
    ]
  }
}
```

![Figure 3 : configuration du subnet 192.168.10.0/24 et du pool .100 à .200](images/fig03.png)

*Figure 3 : configuration du subnet 192.168.10.0/24 et du pool .100 à .200*

- `pools` : plage distribuée automatiquement, de .100 à .200 ;
- `option-data` : passerelle, serveurs DNS et nom de domaine envoyés au client ;
- `valid-lifetime` : durée du bail (1 h). Le client le renouvelle à 900 s (T1), puis auprès de n'importe quel serveur à 1800 s (T2) ;
- `authoritative` : Kea refuse une adresse qui n'appartient pas à ce réseau.

### 1.4 Réservation par adresse MAC

Bloc ajouté à la fin du subnet, après `option-data` :

```json
"reservations": [
  { "hw-address": "08:00:27:75:1e:22", "ip-address": "192.168.10.50" }
]
```

![Figure 4 : réservation de 192.168.10.50 pour la MAC du client Ubuntu](images/fig04.png)

*Figure 4 : réservation de 192.168.10.50 pour la MAC du client Ubuntu*

L'adresse .50 est hors du pool. Kea ne peut donc pas la donner à une autre machine.

## 2. Validation de la syntaxe et redémarrage

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

![Figure 5 : test de la configuration : aucune erreur](images/fig05.png)

*Figure 5 : test de la configuration : aucune erreur*

Aucune ligne ERROR. Le subnet est chargé et Kea écoute sur `eth0`. Les deux WARN sur le multi-threading sont sans effet.

```bash
systemctl restart kea-dhcp4-server
systemctl status kea-dhcp4-server
```

![Figure 6 : le service kea-dhcp4-server est actif](images/fig06.png)

*Figure 6 : le service kea-dhcp4-server est actif*

Même test et redémarrage après l'ajout de la réservation :

```bash
nano /etc/kea/kea-dhcp4.conf
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
systemctl restart kea-dhcp4-server
```

![Figure 7 : validation de la configuration avec la réservation](images/fig07.png)

*Figure 7 : validation de la configuration avec la réservation*

## 3. Observation du cycle DORA

Sur le client, l'ancienne adresse est libérée, puis une nouvelle est demandée :

```bash
sudo dhclient -r enp0s3
sudo dhclient -v enp0s3
ip a
```

![Figure 8 : côté client : les quatre messages DHCP et l'adresse 192.168.10.50](images/fig08.png)

*Figure 8 : côté client : les quatre messages DHCP et l'adresse 192.168.10.50*

- Discover : le client cherche un serveur, en broadcast vers 255.255.255.255 ;
- Offer : le serveur 192.168.10.1 propose 192.168.10.50 ;
- Request : le client accepte cette offre ;
- ACK : le serveur confirme, le bail commence.

Sur le serveur, capture Wireshark sur `eth0` avec le filtre :

```
dhcp
```

Le filtre `bootp` de l'énoncé s'appelle `dhcp` dans les versions récentes de Wireshark.

![Figure 9 : côté serveur : Offer, Request et ACK dans Wireshark](images/fig09.png)

*Figure 9 : côté serveur : Offer, Request et ACK dans Wireshark*

Offer, Request et ACK portent le même identifiant de transaction (0x1a16867c). Le serveur répond du port UDP 67 vers le port 68 du client.

## 4. Vérification de la réservation

```bash
sudo dhclient -r enp0s3 && sudo dhclient -v enp0s3
ip a
```

![Figure 10 : demandes successives : le client reçoit toujours 192.168.10.50](images/fig10.png)

*Figure 10 : demandes successives : le client reçoit toujours 192.168.10.50*

À chaque demande, le client obtient 192.168.10.50. La réservation fonctionne.

## 5. Backend MySQL et API REST

### 5.1 Base de données et utilisateur

```bash
mariadb
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
SET GLOBAL log_bin_trust_function_creators = 1;
EXIT;
```

![Figure 11 : création de la base kea et de son utilisateur](images/fig11.png)

*Figure 11 : création de la base kea et de son utilisateur*

La dernière option autorise le script de Kea à créer ses fonctions et triggers.

### 5.2 Création des tables avec kea-admin

```bash
kea-admin db-init mysql -u kea -p passer123 -n kea
kea-admin db-version mysql -u kea -p passer123 -n kea
```

![Figure 12 : initialisation du schéma Kea, version 30.0](images/fig12.png)

*Figure 12 : initialisation du schéma Kea, version 30.0*

### 5.3 Bascule de Kea vers MySQL

Avec Kea 3.0, MySQL n'est plus intégré au serveur. Il faut charger le hook `libdhcp_mysql.so`.

```bash
ls /usr/lib/x86_64-linux-gnu/kea/hooks/
```

![Figure 13 : hooks disponibles, dont libdhcp_mysql.so](images/fig13.png)

*Figure 13 : hooks disponibles, dont libdhcp_mysql.so*

Dans `kea-dhcp4.conf`, le hook est ajouté et le bloc `lease-database` passe en `mysql` :

```json
"hooks-libraries": [
  { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so" }
],
"lease-database": {
  "type": "mysql",
  "name": "kea",
  "user": "kea",
  "password": "passer123",
  "host": "localhost",
  "port": 3306
},
```

![Figure 14 : hook MySQL et nouveau bloc lease-database](images/fig14.png)

*Figure 14 : hook MySQL et nouveau bloc lease-database*

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

![Figure 15 : test de la configuration : le hook MySQL se charge sans erreur](images/fig15.png)

*Figure 15 : test de la configuration : le hook MySQL se charge sans erreur*

```bash
systemctl restart kea-dhcp4-server
systemctl status kea-dhcp4-server
```

![Figure 16 : Kea redémarre et ouvre la base MySQL (MYSQL_LB_DB opening)](images/fig16.png)

*Figure 16 : Kea redémarre et ouvre la base MySQL (MYSQL_LB_DB opening)*

### 5.4 Écoute de MariaDB

```bash
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

![Figure 17 : ouverture de la configuration de MariaDB](images/fig17.png)

*Figure 17 : ouverture de la configuration de MariaDB*

Ligne modifiée :

```bash
bind-address            = 0.0.0.0
```

![Figure 18 : MariaDB écoute sur toutes les interfaces](images/fig18.png)

*Figure 18 : MariaDB écoute sur toutes les interfaces*

### 5.5 Baux enregistrés dans la base

```bash
mariadb -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, expire FROM lease4;" kea
```

![Figure 19 : le bail de 192.168.10.50 dans la table lease4](images/fig19.png)

*Figure 19 : le bail de 192.168.10.50 dans la table lease4*

Le bail est bien dans MariaDB. `INET_NTOA` affiche l'adresse lisiblement et `HEX` affiche la MAC.

### 5.6 Activation des commandes sur les baux

La commande `lease4-get-all` est fournie par le hook `libdhcp_lease_cmds.so`.

```bash
ls /usr/lib/x86_64-linux-gnu/kea/hooks/ | grep lease
nano /etc/kea/kea-dhcp4.conf
```

![Figure 20 : le hook lease_cmds est présent](images/fig20.png)

*Figure 20 : le hook lease_cmds est présent*

Ajout du socket de contrôle et du second hook :

```json
"control-socket": {
  "socket-type": "unix",
  "socket-name": "/run/kea/kea4-ctrl-socket"
},
"hooks-libraries": [
  { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so" },
  { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
],
```

![Figure 21 : socket de contrôle et hooks mysql et lease_cmds](images/fig21.png)

*Figure 21 : socket de contrôle et hooks mysql et lease_cmds*

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

![Figure 22 : test de la configuration avec les deux hooks](images/fig22.png)

*Figure 22 : test de la configuration avec les deux hooks*

```bash
systemctl restart kea-dhcp4-server
systemctl status kea-dhcp4-server
```

![Figure 23 : Kea redémarre avec les deux hooks](images/fig23.png)

*Figure 23 : Kea redémarre avec les deux hooks*

### 5.7 Agent de contrôle (API REST)

L'API REST est fournie par kea-ctrl-agent. Il reçoit les requêtes HTTP et les transmet à Kea par le socket de contrôle.

```bash
apt install -y kea-ctrl-agent
```

![Figure 24 : installation de kea-ctrl-agent](images/fig24.png)

*Figure 24 : installation de kea-ctrl-agent*

Pendant l'installation, un mot de passe est défini pour l'utilisateur `kea-api`.

```bash
systemctl start kea-ctrl-agent
systemctl status kea-ctrl-agent
```

![Figure 25 : l'agent de contrôle est actif sur 127.0.0.1:8000](images/fig25.png)

*Figure 25 : l'agent de contrôle est actif sur 127.0.0.1:8000*

```bash
systemctl restart kea-ctrl-agent
systemctl status kea-ctrl-agent
ss -tln | grep 8000
```

![Figure 26 : l'agent écoute sur le port 8000](images/fig26.png)

*Figure 26 : l'agent écoute sur le port 8000*

### 5.8 Requête lease4-get-all

```bash
curl -s -u kea-api -X POST http://127.0.0.1:8000/ -H "Content-Type: application/json" -d '{"command":"lease4-get-all","service":["dhcp4"]}' | python3 -m json.tool
```

![Figure 27 : réponse de l'API : un bail actif](images/fig27.png)

*Figure 27 : réponse de l'API : un bail actif*

- `"result": 0` : la commande a réussi ;
- `ip-address` et `hw-address` : 192.168.10.50 pour la MAC du client Ubuntu ;
- `valid-lft` : bail de 3600 s ;
- `state: 0` : le bail est actif.

L'API, la base et le client donnent la même information.

