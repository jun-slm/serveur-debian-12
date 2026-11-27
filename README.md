# Installation et administration d’un serveur Debian 12

**Auteur :** Junaid Saleem - BTS SIO, option SISR (1re année)  
**Contexte :** TP « Projet Canterlot » réalisé sur VMware Workstation.

## Objectif

Mettre en place un serveur Debian administrable : réseau statique, nom d’hôte, paquets d’administration et comptes utilisateurs avec des droits maîtrisés.

> Les parties 5 à 7 (dossier de partage et ACL, tests d’accès, automatisation et services) sont en cours de rédaction et ne sont donc pas présentées ici.

## 1. Installation

Installation de Debian 12 dans une machine virtuelle VMware Workstation :
- Utilisateur principal : `junaid-00`
- Partitionnement : assisté, disque entier, une seule partition de 100 Go.

## 2. Vérifications et configuration post-installation

### 2.1 Suppression de NetworkManager

```bash
apt purge network-manager network-manager-gnome -y
apt autoremove -y
```

`purge` supprime l’outil et ses fichiers de configuration résiduels ; `autoremove` retire les dépendances devenues inutiles.

### 2.2 Configuration du réseau en statique

Après vérification des interfaces avec `ip address`, configuration de `ens33` dans `/etc/network/interfaces` :

```text
auto ens33
iface ens33 inet static
    address 192.168.217.X
    netmask 255.255.255.0
    gateway 192.168.217.2
```

La passerelle NAT VMware utilisée pendant le TP est `192.168.217.2`. Les DNS sont définis dans `/etc/resolv.conf` :

```text
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Passer la carte réseau VMware en mode NAT, puis appliquer la configuration :

```bash
systemctl restart networking
```

> Remplacer `192.168.217.X` par une adresse disponible et adaptée au réseau de la machine virtuelle.

### 2.3 Nom de la machine

```bash
hostnamectl set-hostname junaid
```

Mettre également à jour `/etc/hosts` avec l’entrée :

```text
127.0.1.1 junaid
```

Puis redémarrer :

```bash
systemctl reboot
```

### 2.4 Tests de vérification

```bash
ip a
ping -c 3 192.168.217.2
ping -c 3 8.8.8.8
```

Vérifier également la résolution DNS vers `deb.debian.org`.

## 3. Installation de paquets

```bash
apt update
apt install -y tree vim open-vm-tools open-vm-tools-desktop sudo acl bash-completion
```

Vérification :

```bash
dpkg -l | grep tree
dpkg -L tree
```

### Comprendre APT et DPKG

| Commande | Rôle |
|---|---|
| `apt install <paquet>` | Télécharge depuis les dépôts, résout les dépendances et invoque dpkg. |
| `apt-cache policy <paquet>` | Affiche les versions installée et candidate ainsi que les priorités. |
| `dpkg -l <motif>` | Affiche l’état des paquets (`ii` : installé ; `rc` : supprimé, configuration conservée). |
| `dpkg -L <paquet>` | Liste les fichiers installés par un paquet. |

## 4. Création et gestion des utilisateurs

### 4.1 Création d’un compte

```bash
useradd -m -s /bin/bash <utilisateur>
passwd <utilisateur>
```

`-m` crée le dossier personnel et `-s /bin/bash` définit le shell par défaut.

### 4.2 Droits sudo limités

Exemple de configuration d’un utilisateur autorisé à exécuter certaines commandes `systemctl` :

```bash
visudo -f /etc/sudoers.d/<utilisateur>
```

Contenu proposé dans le TP :

```text
<utilisateur> ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart *, /usr/bin/systemctl status *
```

### 4.3 Expiration d’un compte

```bash
chage -E 2026-12-31 <utilisateur>
chage -l <utilisateur>
```

`chage -l` permet de vérifier les règles de validité et la date d’expiration du compte.

## Compétences travaillées

- Installation d’un système Linux dans une machine virtuelle.
- Configuration d’une adresse IP statique et des DNS.
- Gestion des paquets avec APT et DPKG.
- Gestion des utilisateurs, des mots de passe et des droits sudo.
- Vérification de la connectivité réseau.

## Auteur

Junaid Saleem - [LinkedIn](https://linkedin.com/in/junaidsaleem-contact)
