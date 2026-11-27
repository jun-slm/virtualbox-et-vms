# Configuration de postes de développement sous VirtualBox (TinyCore et Ubuntu 24.04)

Mise en place, administration et configuration de machines virtuelles sous VirtualBox dans le cadre du projet de 1re année de BUT Informatique (IUT de Vélizy).

## 1. TinyCore Linux (Environnement minimaliste)

* **Objectif :** Découverte d'une distribution Linux ultra-légère fonctionnant intégralement en mémoire vive (RAM).
* **Travaux réalisés :**
  * Création d'une machine virtuelle à faibles ressources matérielles sous VirtualBox.
  * Compréhension de la persistance des données (sauvegarde des configurations sur disque virtuel) et installation d'extensions logicielles.

## 2. Ubuntu 24.04 LTS (Poste de travail complet)

### Gestion des utilisateurs et droits d'administration
* Création de comptes utilisateurs standards dédiés au développement (`adduser` / `useradd`).
* Attribution des privilèges d'administration par l'ajout de l'utilisateur au **groupe `sudo`** (`usermod -aG sudo <utilisateur>`).
* Vérification de l'élévation des privilèges via l'exécution de commandes administratives.

### Ergonomie et intégration hôte-invité (Guest Additions)
* Montage de l'image ISO des **VirtualBox Guest Additions** depuis le menu périphériques de la VM.
* Installation des paquets prérequis à la compilation des modules noyau (`build-essential`, `dkms`, `linux-headers-$(uname -r)`).
* Exécution du script d'installation (`VBoxLinuxAdditions.run`) et redémarrage pour activer l'ajustement automatique de la résolution d'écran et le presse-papiers partagé.

### Partage de fichiers (Dossiers partagés)
* Configuration d'un répertoire partagé entre le système hôte et la VM Ubuntu dans les paramètres de VirtualBox (montage automatique).
* Ajout de l'utilisateur courant au groupe système **`vboxsf`** (`sudo usermod -aG vboxsf $USER`) afin d'obtenir les droits de lecture et d'écriture dans `/media/sf_<nom_du_dossier>`.

## Auteurs
* **Junaid Saleem** - [GitHub](https://github.com/jun-slm)
