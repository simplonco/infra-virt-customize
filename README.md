---
title: "Virt-customize"
description: "Préparer et personnaliser une image de machine virtuelle avant son premier démarrage avec virt-customize, puis créer une VM Proxmox basée sur cette image."
show_toc: true
---

## 😎 Introduction

Dans un environnement où l'automatisation est essentielle, **déployer une machine virtuelle préconfigurée** est un gain de temps pour les administrateurs systèmes et DevOps.

Ce serait merveilleux que l'on puisse **préparer et configurer des images de machines virtuelles avant leur premier démarrage**, sans intervention manuelle.

C'est ici qu’intervient **`virt-customize`**, un outil qui permet de **modifier une image de disque virtuel sans la démarrer**, garantissant ainsi une standardisation des déploiements.

![](images/introduction-virt-customize.png)

## 🎯 Objectifs

- ✅ **Comprendre le fonctionnement de `virt-customize`** et son rôle dans l’administration des systèmes virtualisés.
- ✅ **Modifier une image de machine virtuelle sans la démarrer**, en ajoutant ou modifiant des fichiers et configurations.
- ✅ **Automatiser l'installation de logiciels**, la configuration des utilisateurs, et la personnalisation des services.
- ✅ **Préparer une image prête à l'emploi** pour des déploiements standardisés sous Proxmox.

## 👉 Pré-requis

Avant de réaliser cette ressource, assure-toi que tu maîtrises les concepts de manipulation de machines virtuelles en CLI sous Proxmox en ayant validé la ressource suivante :

[Voir la ressource "Proxmox - Gestion des machines virtuelles en CLI"](https://simplonco.github.io/infra-proxmox-gestion-des-machines-virtuelles-en-cli/)

Assure-toi aussi que tu disposes des éléments suivants :

- ✅ Un hyperviseur Proxmox déployé dans ton logiciel de virtualisation préféré
- ✅ Un accès root à cet hyperviseur, idéalement depuis un terminal SSH pour pouvoir plus facilement copier/coller les commandes

## 📋 Présentation

### Qu’est-ce que virt-customize ?

`virt-customize` est un outil qui permet de **modifier une image de disque d’une machine virtuelle sans la démarrer**.

Il fait partie de la suite **`libguestfs`**, qui fournit des outils pour manipuler et modifier des disques de machines virtuelles en mode hors ligne.

Avant `virt-customize`, il fallait **monter manuellement une image disque** pour y faire des modifications, ou alors **démarrer la VM et exécuter des commandes post-installation**.

Cela peut poser plusieurs problèmes :

- ❌ **Perte de temps** : démarrer la VM juste pour faire des modifications n’est pas efficace
- ❌ **Complexité** : monter manuellement une image et copier des fichiers est fastidieux
- ❌ **Incohérences** : chaque VM déployée pouvait être légèrement différente selon l’intervention humaine

**`virt-customize` a été développé pour répondre à ces défis en permettant une modification rapide et standardisée des images de VM.**

`virt-customize` permet de :

- Ajouter, supprimer ou modifier des fichiers directement sur une image de VM
- Créer des utilisateurs et modifier leurs mots de passe avant le premier démarrage
- Installer des paquets directement dans l’image
- Configurer des services, modifier des fichiers (configuration ou autre)
- Injecter des clés SSH pour automatiser l’accès à la VM sans mot de passe
- Exécuter des scripts ou des commandes pour préparer une image de VM avant le déploiement

### Cas d’usage en entreprise

`virt-customize` est particulièrement utile dans les environnements où l’on doit **automatiser la gestion des images système**.

Voici quelques exemples concrets d’utilisation.

**Création d’images standardisées pour un Cloud privé**  
Une entreprise veut fournir **des VMs Debian 12 prêtes à l’emploi** à ses équipes de développement. **Plutôt que de configurer chaque VM manuellement**, elle crée **une image de base avec `virt-customize`** qui inclut :

- Un utilisateur `devops`.
- Un accès SSH sécurisé.
- Les outils `docker`, `git`, `vim` préinstallés.
- Une bannière personnalisée affichée lors de la connexion (`motd`).

***Déploiement rapide d’un environnement de test***  
Dans un environnement CI/CD, des machines virtuelles doivent être créées et supprimées rapidement. Plutôt que d’installer manuellement des paquets et de configurer chaque VM après le déploiement, l’équipe **prépare une image avec `virt-customize`** et l’utilise pour chaque test.

***Automatisation de la gestion des images système***  
Une entreprise souhaite **maintenir des images propres et à jour**. Un script exécute régulièrement `virt-customize` pour **appliquer les mises à jour et recompiler une image prête à l’emploi**.

Les cas d'utilisation présentés ne sont pas les seuls, mais cela te donne une idée des possibilités offertes par cet outil, et du temps que tu gagneras à l'utiliser !

## 📌 Installation

Tu peux utiliser virt-customize sur n'importe quelle distribution Linux.

Sur Proxmox, l'outil est installé par défaut.

✨ Vérifie qu'il est bien présent sur ton Proxmox :

```bash
virt-customize --version
```

✨ Si tu souhaites l'installer sur une distribution Debian, par exemple pour manipuler des images disque de VM en local avant de les transférer sur ton hyperviseur, installe le paquet `libguestfs-tools` :

```bash
apt update && apt install libguestfs-tools -y
```

Le paquet **libguestfs** fournit de nombreux utilitaires qui permettent d'interagir avec les images de disque des VM.

On retrouve par exemple :

- `guestmount` et `guestunmount` qui permettent de monter et démonter les systèmes de fichiers invités sur l'hôte
- `virt-filesystems` qui permet de lister les systèmes de fichiers, partitions et périphériques bloc présents sur l'image disque de l'invité
- `virt-cat` qui permet d'afficher le contenu d'un fichier de l'image disque
- `virt-ls` qui est l'équivalent de la commande `ls` pour afficher le contenu d'un répertoire
- `virt-customize` que nous allons principalement étudier dans cette ressource

```bash
root@pve1:~# virt-
virt-alignment-scan      virt-edit                virt-p2v-make-kickstart
virt-builder             virt-filesystems         virt-p2v-make-kiwi
virt-builder-repository  virt-format              virt-rescue
virt-cat                 virt-get-kernel          virt-resize
virt-copy-in             virt-index-validate      virt-sparsify
virt-copy-out            virt-inspector           virt-sysprep
virt-customize           virt-log                 virt-tail
virt-df                  virt-ls                  virt-tar-in
virt-dib                 virt-make-fs             virt-tar-out
virt-diff                virt-p2v-make-disk       virt-win-reg
```

Même si le paquet **libguestfs** s'installe principalement sur un système de type Linux, il est capable d'interagir avec des images Linux bien sûr, mais aussi Windows. La syntaxe des commandes sera néanmoins un peu différente.

## 📝 Préparation

### Téléchargement de l'image

Dans cette partie, tu vas préparer ton environnement en récupérant une image Debian au format **qcow2** sur ta machine Proxmox.

Pour rappel, les images de machines virtuelles existent sous plusieurs formats : `qcow2`, `raw`, `img`, `vmdk`, `vhd`...

**Virt-customize** est capable de traiter des images disque au format `qcow2`, `raw` et `img`. Si tu disposes d'autres formats, il est nécessaire de les convertir (avec `qemu-img convert`) vers ces formats pour être compatible avec `virt-customize`.

✨ La première chose à faire, c'est de connaître le lien de téléchargement de l'image que tu souhaites utiliser. Dans cette ressource, nous allons utiliser la dernière image de Debian. Rends-toi sur le site officiel de Debian avec ton navigateur : [https://www.debian.org/distrib/](https://www.debian.org/distrib/)

![](images/debian-images-cloud.png)

✨ Nous voulons récupérer une image au format `.qcow2`, donc effectue un clic droit sur le lien pour copier le chemin de téléchargement de l'image Debian. Dans l'exemple, le lien est : `https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-nocloud-amd64.qcow2`

✨ Depuis Proxmox, place-toi dans le répertoire `/tmp` et télécharge l'image de Debian :

```bash
root@pve1:~# cd /tmp

root@pve1:/tmp# wget https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-nocloud-amd64.qcow2
```

✨ Ton image est bien présente dans ton répertoire :

```bash
root@pve1:/tmp# ls -l
total 406992
-rw-r--r-- 1 root root 416745984 Feb 10 17:33 debian-12-nocloud-amd64.qcow2 
```

Virt-customize peut fonctionner avec plusieurs types d'image : le format `.qcow2` et les formats `.raw` ou `.img`.  
Ces images sont en fait des images de disques virtuels, donc rien à voir avec le format `.iso` dont tu te sers traditionnellement pour créer des VM.
{:.alert-info}

### Vérifier et manipuler une image

Avant d’utiliser `virt-customize` pour modifier une image, tu peux obtenir des infos sur celle-ci, et t’assurer que le fichier est bien lisible et compatible.

✨ Tu peux obtenir des infos sur l'image avec la commande `qemu-img info` :

```bash
root@pve1:/tmp# qemu-img info debian-12-nocloud-amd64.qcow2
image: debian-12-nocloud-amd64.qcow2
file format: qcow2
virtual size: 3 GiB (3221225472 bytes)
disk size: 397 MiB
cluster_size: 65536
Format specific information:
    compat: 1.1
    compression type: zlib
    lazy refcounts: false
    refcount bits: 16
    corrupt: false
    extended l2: false
Child node '/file':
    filename: debian-12-nocloud-amd64.qcow2
    protocol type: file
    file length: 397 MiB (416745984 bytes)
    disk size: 397 MiB
```

✨ Tu peux aussi utiliser `virt-ls` pour lister les fichiers et dossiers présents dans une image sans la monter :

```bash
root@pve1:/tmp# virt-ls -a debian-12-nocloud-amd64.qcow2 /
bin
boot
dev
etc
home
lib
lib64
lost+found
media
mnt
opt
proc
root
run
sbin
srv
sys
tmp
usr
var
```

✨ Et afficher le contenu d’un fichier spécifique dans l’image avec `virt-cat` :

```bash
root@pve1:/tmp# virt-cat -a debian-12-nocloud-amd64.qcow2 /etc/os-release
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

Notre image de Debian est bien celle que l'on souhaite : **Debian 12 Bookworm**.

## 🔧 Mise en Pratique

Voici les principales options de `virt-customize` :

| Option            | Description                             |
| ----------------- | --------------------------------------- |
| `-a <image>`      | Spécifie l’image disque à modifier      |
| `--root-password` | Change le mot de passe root             |
| `--install`       | Installe des paquets logiciels          |
| `--run-command`   | Exécute une commande dans l’image       |
| `--edit`          | Modifie un fichier existant             |
| `--upload`        | Ajoute un fichier externe dans l’image  |
| `--ssh-inject`    | Injecte une clé SSH pour un utilisateur |

Parcours la documentation sur les multitudes de possibilités de `virt-customize` : [https://libguestfs.org/virt-customize.1.html](https://libguestfs.org/virt-customize.1.html)
{:.alert-info}

### Ajouter et gérer des utilisateurs

Dans un environnement virtualisé, il est souvent nécessaire de **préconfigurer des comptes utilisateurs** pour faciliter l’accès aux VM après leur déploiement.

✨ Si l'on souhaite modifier le mot de passe de root :

```bash
virt-customize -a /tmp/debian-12-nocloud-amd64.qcow2 --root-password password:wilder
```

✨ Créer un utilisateur devops avec des permissions `sudo` :

```bash
virt-customize -a /tmp/debian-12-nocloud-amd64.qcow2 --run-command 'useradd -m -s /bin/bash devops'
virt-customize -a /tmp/debian-12-nocloud-amd64.qcow2 --run-command 'echo "devops ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers'
```

✨ Vérifions avec `virt-ls` et `virt-cat` :

```bash
virt-ls -a /tmp/debian-12-nocloud-amd64.qcow2 /home
devops

virt-cat -a /tmp/debian-12-nocloud-amd64.qcow2 /etc/sudoers
...

# User privilege specification
root    ALL=(ALL:ALL) ALL

# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL

# See sudoers(5) for more information on "@include" directives:

@includedir /etc/sudoers.d
devops ALL=(ALL) NOPASSWD: ALL
```

Après ces commandes, l’utilisateur `devops` pourra se connecter avec les privilèges `sudo` dès le premier démarrage.

### Injecter des clés SSH

Lorsqu’on prépare une VM pour un accès distant, **l’ajout d’une clé SSH** pour un utilisateur précis permet de se connecter sans mot de passe.

✨ Génère une paire de clés SSH sur ton poste local avec `ssh-keygen` :

```bash
ssh-keygen -m PEM -t ed25519 -b 256 -C "devops@deb12_virt-customize" -f ~/.ssh/id_ed25519_deb12_virt-customize -N wilder
```

✨ Transfère la clé publique `id_ed25519_deb12_virt-customize.pub` sur Proxmox avec `scp` :

```bash
ju@mx:~$ scp /home/ju/.ssh/id_ed25519_deb12_virt-customize.pub root@10.10.10.1:/root/.ssh/
root@10.10.10.1's password: 
id_ed25519_deb12_virt-customize.pub           100%  109    80.8KB/s   00:00 
```

On transfère la clé publique dans le répertoire `.ssh` de `root` car c'est avec cet utilisateur que nous exécutons les commandes `virt-customize`. De ce fait, lorsqu'on va vouloir transférer la clé publique dans l'image, `virt-customize` recherchera la clé dans le répertoire `/root/.ssh`.
{:.alert-info}

✨ La clé publique est présente dans `/root/.ssh/` de ton serveur Proxmox :

```bash
root@pve1:~# ls -l ~/.ssh/
-rw-r--r-- 1 root root  109 Feb 27 12:43 id_ed25519_deb12_virt-customize.pub
```

✨ Tu peux alors ajouter la clé publique `id_ed25519_deb12_virt-customize.pub` à l’utilisateur `devops` :

```bash
virt-customize -a /tmp/debian-12-nocloud-amd64.qcow2 --ssh-inject devops:file:$HOME/.ssh/id_ed25519_deb12_virt-customize.pub
```

✨ Vérifie que la clé a bien été ajoutée :

```bash
root@pve1:~# virt-cat -a /tmp/debian-12-nocloud-amd64.qcow2 /home/devops/.ssh/authorized_keys

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIN1xGP9F9MCszG5Cl+2HPHkxcoiAxnX2cCtdjFLUjUde devops@deb12_virt-customize
```

L’utilisateur `devops` pourra se connecter en SSH après le déploiement de la VM.

### Installer des paquets

Pour éviter d’installer manuellement des logiciels après le déploiement d’une VM, `virt-customize` permet **d’installer des paquets directement dans l’image**.

✨ Nous allons installer `htop` et `curl` :

```bash
virt-customize -a /tmp/debian-12-nocloud-amd64.qcow2 --install htop,curl
```

✨ Vérifie que les paquets sont bien installés dans l’image :

```bash
virt-ls -a /tmp/debian-12-nocloud-amd64.qcow2 /usr/bin | grep -E 'htop|curl'
curl
htop
```

Les logiciels seront disponibles dès le premier boot de la VM.

### Modifier un fichier

Il est souvent nécessaire de modifier des fichiers de configuration **sans avoir besoin de démarrer la VM**.

✨ Par exemple, on peut vouloir modifier `/etc/hosts` pour ajouter une nouvelle entrée :

```bash
virt-customize -a /tmp/debian-12-nocloud-amd64.qcow2 --run-command "echo '192.168.1.100 monserveur.local' >> /etc/hosts"
```

✨ Puis vérifier l'entrée :

```bash
root@pve1:~# virt-cat -a /tmp/debian-12-nocloud-amd64.qcow2 /etc/hosts
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters

192.168.1.100 monserveur.local
```

✨ On peut même modifier une ligne d'un fichier, à la manière de `sed` (c'est la même syntaxe) :

```bash
root@pve1:~# virt-customize -a /tmp/debian-12-nocloud-amd64.qcow2 --edit /etc/ssh/sshd_config:'s/^#PasswordAuthentication yes/PasswordAuthentication no/'
```

Dans la commande précédente, nous avons modifié le fichier de configuration de `ssh` afin de ne pas accepter les connexions par mot de passe.  
Évidemment, il faut être prudent avec cette commande : cela nécessite d'avoir au préalable déposé une clé publique sur le serveur…
{:.alert-warning}

### Générer plusieurs versions d’images préconfigurées

Dans certaines infrastructures, il peut être nécessaire d’avoir **plusieurs variantes d’images** selon l’environnement (**développement, production, test**).  
Avec `virt-customize`, on peut générer facilement des images adaptées à différents besoins.

✨ Créer plusieurs versions d’images avec des configurations spécifiques :

```bash
cp /tmp/debian-12-nocloud-amd64.qcow2 /tmp/debian-12-dev.qcow2
virt-customize -a /tmp/debian-12-dev.qcow2 --write /etc/motd:"Environnement de développement"
virt-customize -a /tmp/debian-12-dev.qcow2 --install docker,git

cp /tmp/debian-12-nocloud-amd64.qcow2 /tmp/debian-12-prod.qcow2
virt-customize -a /tmp/debian-12-prod.qcow2 --write /etc/motd:"Serveur de production"
virt-customize -a /tmp/debian-12-prod.qcow2 --install fail2ban,ufw
```

Avec ce processus, il est facile de créer plusieurs variantes d’images adaptées à différents besoins.

## 💻 Créer une VM basée sur l'image personnalisée

### Créer un modèle

✨ À l'aide des commandes `qm create`, nous allons créer une VM :

```bash
qm create 950 --name template-deb12-virtcustomize --ostype l26 --memory 2048 --net0 virtio,bridge=vmbr0 --cpu cputype=host --cores 2 --sockets 1 
```

On a utilisé une nouvelle option lors de la création de la VM, l'option `--ostype`. Il s'agit simplement d'indiquer le type de VM que nous allons créer : Linux, Windows…  
Les valeurs possibles pour cette option sont les suivantes :

- `other` : unspecified OS
- `wxp` : Microsoft Windows XP
- `w2k` : Microsoft Windows 2000
- `w2k3` : Microsoft Windows 2003
- `w2k8` : Microsoft Windows 2008
- `wvista` : Microsoft Windows Vista
- `win7` : Microsoft Windows 7
- `win8` : Microsoft Windows 8/2012/2012r2
- `win10` : Microsoft Windows 10/2016/2019
- `win11` : Microsoft Windows 11/2022/2025
- `l24` : Linux 2.4 Kernel
- `l26` : Linux 2.6 - 6.X Kernel
- `solaris` : Solaris/OpenSolaris/OpenIndiania kernel

Doc : [https://pve.proxmox.com/wiki/Manual:_qm.conf](https://pve.proxmox.com/wiki/Manual:_qm.conf)

![](images/vm-950-creee.png)

✨ Notre machine créée, nous allons importer l'image Debian précédemment téléchargée à l'aide de la commande `qm importdisk`, afin de rattacher l'image `qcow2` à notre futur modèle, dans le stockage de type lvm :

```bash
qm importdisk 950 /tmp/debian-12-nocloud-amd64.qcow2 local-lvm
...
unused0: successfully imported disk 'local-lvm:vm-950-disk-0'
```

![](images/disque-importe-local-lvm.png)

✨ Le disque est bien importé dans le stockage lvm et appartient bien à la VM 950, mais il n'est rattaché à aucun contrôleur de disque. Nous allons le rattacher au contrôleur `scsi0` :

```bash
qm set 950 --scsi0 local-lvm:vm-950-disk-0
```

![](images/disque-rattache-scsi0.png)

✨ Transformons notre VM 950 en un template :

```bash
qm template 950
```

Ta VM 950 basée sur l'image Debian est maintenant devenue un template.  
C'est à partir de ce template que nous pourrons créer d'autres VM.

### Créer la VM

✨ Crée une nouvelle VM basée sur ton template :

```bash
qm clone 950 951 --name cloned-deb12-virtcustomize --full true
```

![](images/vm-951-clonee.png)

### ✅ Vérifications

Vérifions si nos configurations ont bien été implémentées.

✨ Configure l’ordre de boot avant le démarrage :

```bash
qm set 951 --boot order=scsi0
```

✨ Démarre ta VM :

```bash
qm start 951
```

✨ Et vérifie toutes les configurations que nous avons apportées à la VM :

- Connecte-toi en ssh sur ta nouvelle VM en utilisant l'utilisateur `devops`, en indiquant le chemin vers la clé privée que tu as générée précédemment ainsi que le mot de passe de la clé ssh :

```bash
ju@mx:~$ ssh -i ~/.ssh/id_ed25519_deb12_virt-customize devops@10.10.10.20
Enter passphrase for key '/home/ju/.ssh/id_ed25519_deb12_virt-customize': 

...

devops@localhost:~$ 
```

Parfait, la connexion en ssh est conforme à notre configuration.

- Vérifie le mot de passe `root` (dans cette ressource, on a utilisé le mot de passe `wilder`) :

```bash
devops@localhost:~$ su -
Password: 
root@localhost:~# 
```

Le mot de passe `root` est bien celui indiqué.

- Essayons d'utiliser la commande `sudo` avec l'utilisateur `devops` :

```bash
devops@localhost:~$ sudo apt update
```

L'utilisateur `devops` dispose bien des droits sudo, sans mot de passe, comme configuré précédemment.

- Vérifions si les paquets `htop` et `curl` sont présents :

```bash
devops@localhost:~$ which htop
/usr/bin/htop
devops@localhost:~$ which curl
/usr/bin/curl
```

Les paquets sont bien présents.

- Vérifions maintenant le contenu du fichier `/etc/hosts` :

```bash
devops@localhost:~$ cat /etc/hosts
127.0.0.1	localhost
::1		localhost ip6-localhost ip6-loopback
ff02::1		ip6-allnodes
ff02::2		ip6-allrouters

192.168.1.100 monserveur.local
```

L'entrée est bien présente.

## ☝️ Résumé

Cette ressource d'introduction à **virt-customize** t'a permis de comprendre cet outil, ses usages et ses avantages dans l'administration des machines virtuelles.

À présent, tu devrais être capable de préparer une image système préconfigurée avant son premier démarrage.

D'autres solutions bien plus pointues peuvent nous permettre d'automatiser le déploiement et la configuration de machines virtuelles (Cloud-init, Ansible, Terraform...), mais il s'agit là d'une introduction au concept d'automatisation en environnement virtualisé.

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quel est l'objectif principal de `virt-customize` ?", "options": ["Modifier une image de machine virtuelle sans la démarrer.", "Démarrer une machine virtuelle pour y appliquer des configurations.", "Automatiser la personnalisation des images de VM avant leur déploiement.", "Convertir une machine virtuelle en conteneur Docker."], "correct": [0, 2]}, {"question": "Quelle commande permet d’ajouter un fichier `config.sh` dans `/root/` de l’image `debian.qcow2` ?", "options": ["`virt-customize -a debian.qcow2 --copy /config.sh:/root/config.sh`", "`virt-customize -a debian.qcow2 --upload config.sh:/root/config.sh`", "`virt-customize -a debian.qcow2 --add config.sh:/root/config.sh`", "`virt-customize --modify debian.qcow2 --add-file config.sh:/root/config.sh`"], "correct": 1}, {"question": "Quelle commande permet de modifier le fichier `/etc/motd` pour afficher \"Bienvenue\" au démarrage de la VM ?", "options": ["`virt-customize -a debian.qcow2 --modify /etc/motd:\"Bienvenue\"`", "`virt-customize -a debian.qcow2 --run-command \"echo 'Bienvenue' > /etc/motd\"`", "`virt-customize -a debian.qcow2 --run \"/etc/motd='Bienvenue'\"`", "`virt-customize -a debian.qcow2 --write /etc/motd=\"Bienvenue\"`"], "correct": 1}, {"question": "Quelle commande permet d'installer les paquets `htop` et `curl` dans une image VM avec `virt-customize` ?", "options": ["`virt-customize -a debian.qcow2 --execute \"apt install -y htop curl\"`", "`virt-customize -a debian.qcow2 --install htop,curl`", "`virt-customize -a debian.qcow2 --add-package htop,curl`", "`virt-customize -a debian.qcow2 --dpkg htop,curl`"], "correct": 1}, {"question": "Quelle commande permet d’ajouter un utilisateur `admin` avec accès `sudo` dans l’image ?", "options": ["`virt-customize -a debian.qcow2 --create-user admin --sudo`", "`virt-customize -a debian.qcow2 --install-user admin --sudo`", "`virt-customize -a debian.qcow2 --run-command \"useradd -m -s /bin/bash admin && echo 'admin ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers\"`", "`virt-customize -a debian.qcow2 --add-user admin --run \"echo 'admin ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers\"`"], "correct": 2}, {"question": "Quelle commande permet de tester le contenu d’un fichier dans une image sans la démarrer ?", "options": ["`virt-exec -a debian.qcow2 --cat /etc/motd`", "`virt-test -a debian.qcow2 --read /etc/motd`", "`virt-cat -a debian.qcow2 /etc/motd`", "`virt-show -a debian.qcow2 /etc/motd`"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

Tu es **administrateur système** dans une entreprise qui souhaite **automatiser le déploiement et la gestion de son infrastructure virtuelle** sous **Proxmox**.

Il t'est demandé de créer un script Bash qui **automatise la création et le déploiement d’une image préconfigurée sous Proxmox**.

Ton script devra réaliser les actions suivantes :

- Se placer dans le répertoire `/tmp`
- Télécharger une image Debian 12 au format `.qcow2` dans ce répertoire
- Faire une copie de cette image et l'appeler `Deb12-sysadmin.qcow2`
- Personnaliser l'image `Deb12-sysadmin.qcow2` en utilisant les commandes **virt-customize** pour :
    - Configurer le mot de passe `root`
    - Créer un utilisateur (ton prénom) et un mot de passe
    - Faire en sorte que cet utilisateur puisse utiliser sudo sans mot de passe
    - Installer l'agent `qemu-guest-agent`
    - Configurer le Timezone sur `Europe/Paris`
    - Générer une paire de clés SSH de type ed25519 avec un mot de passe sur la clé privée
    - Configurer le serveur ssh pour écouter sur le port 2222, n'autoriser que l'authentification par clé, et créer une bannière qui affiche `Bienvenue sur ton nouveau serveur $user` lors de la connexion via ssh avec l'utilisateur
- Créer une VM d'après cette image
- Démarrer la VM

Réalise ensuite un test de connexion ssh avec l'utilisateur configuré, afin de vérifier que le serveur est opérationnel.

**Contraintes :**

- Ton script utilisera des variables pour déclarer la plupart des éléments à configurer (nom de l'image, mot de passe, nom d'utilisateur, clé ssh...). En bref, tout ce que tu peux déclarer en variable.
- N'oublie pas de commenter ton script !

### 🧐 Critères de réussite

- Ton script crée bien la VM comme demandé.
