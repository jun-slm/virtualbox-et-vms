# Configuration de machines virtuelles sous VirtualBox (TinyCore et Ubuntu)

Ce guide détaille la mise en place, la configuration et l'administration de machines virtuelles sous VirtualBox, réalisé dans le cadre de la SAE sur les postes de développement Linux en première année de BUT Informatique à l'IUT de Vélizy.

## 1\. Environnement TinyCore Linux

TinyCore est une distribution Linux extrêmement légère (de l'ordre de quelques dizaines de mégaoctets) conçue pour fonctionner entièrement en mémoire vive (RAM).

### Objectifs et manipulation

-   **Démarrage minimaliste :** Lancement rapide et analyse du comportement d'un système sans stockage persistant par défaut.
    
-   **Gestion des extensions :** Chargement à la demande d'outils et de paquets supplémentaires via l'outil de gestion de paquets de la distribution.
    
-   **Persistance des données :** Configuration des mécanismes de sauvegarde (backup) et de restauration pour conserver les configurations utilisateur et les fichiers d'une session à l'autre après redémarrage.
    

## 2\. Configuration d'une machine virtuelle Ubuntu 24.04 LTS

Ce volet aborde l'administration de base d'un système Linux complet destiné au développement.

### Gestion des utilisateurs et des privilèges

-   **Création de comptes :** Ajout d'utilisateurs secondaires avec des répertoires personnels dédiés.
    
-   **Groupe sudo :** Configuration des droits d'administration en rattachant l'utilisateur au groupe `sudo` pour l'exécution de commandes privilégiées avec la commande `sudo`.
    

### Amélioration de l'ergonomie et de l'intégration (Guest Additions)

-   **Installation des outils invités :** Montage de l'image ISO des Guest Additions de VirtualBox dans la machine virtuelle.
    
-   **Compilation et dépendances :** Installation des outils nécessaires (`build-essential`, `linux-headers`) pour compiler les modules du noyau.
    
-   **Fonctionnalités activées :** Ajustement dynamique de la résolution d'écran lors du redimensionnement de la fenêtre, et activation du presse-papiers partagé entre l'hôte et l'invité.
    

### Partage de fichiers (Dossiers partagés)

-   **Mise en place :** Définition d'un dossier sur la machine hôte (Windows ou Linux) accessible depuis la machine virtuelle invitée.
    
-   **Montage et permissions :** Utilisation des commandes de montage de dossiers partagés VirtualBox (`vboxsf`) et ajout de l'utilisateur au groupe idoine pour manipuler les fichiers sans nécessiter les privilèges root à chaque accès.

## Auteur
* **Junaid Saleem** - [GitHub](https://github.com/jun-slm)
