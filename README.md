# Configuration de machines virtuelles sous VirtualBox (TinyCore et Ubuntu)

**Auteur :** Junaid Saleem , BUT Informatique

**Contexte :** SAE « Installation d’un poste pour le développement ».

## Objectif

Mettre en place et configurer des machines virtuelles sous VirtualBox (TinyCore et Ubuntu 24.04), gérer les utilisateurs, installer les Guest Additions et configurer des dossiers partagés.

## 1. Environnement TinyCore Linux

TinyCore est une distribution Linux extrêmement légère conçue pour fonctionner entièrement en mémoire vive (RAM).

### 1.1 Objectifs et manipulations
* Démarrage minimaliste et analyse du comportement d'un système sans stockage persistant par défaut.
* Gestion des extensions et chargement à la demande d'outils et de paquets supplémentaires.
* Configuration des mécanismes de persistance des données pour conserver les configurations utilisateur d'une session à l'autre.

## 2. Configuration d’une machine virtuelle Ubuntu 24.04 LTS

Ce volet aborde l'administration de base d'un système Linux complet destiné au développement.

### 2.1 Gestion des utilisateurs et des privilèges
* **Création de comptes :** Ajout d’utilisateurs secondaires avec des répertoires personnels dédiés.
* **Groupe sudo :** Configuration des droits d'administration en rattachant l'utilisateur au groupe `sudo` pour exécuter des commandes privilégiées.

### 2.2 Installation des Guest Additions
* **Prérequis :** Installation des dépendances et des en-têtes du noyau pour compiler les modules.
* **Montage de l'ISO :** Insertion de l'image des outils invités VirtualBox.
* **Fonctionnalités :** Activation de l'ajustement dynamique de la résolution d'écran et du presse-papiers partagé.

### 2.3 Configuration de dossiers partagés
* **Mise en place :** Définition d'un dossier sur la machine hôte accessible depuis la machine virtuelle invitée.
* **Montage :** Utilisation des commandes de montage VirtualBox (`vboxsf`) et gestion des permissions d'accès pour l'utilisateur.

## Compétences travaillées

- Création et paramétrage de machines virtuelles sous VirtualBox.
- Utilisation de systèmes ultra-légers (TinyCore) et standard (Ubuntu 24.04).
- Gestion des utilisateurs et des privilèges administratifs (groupe sudo).
- Intégration système (Guest Additions et dossiers partagés).

## Auteur

Junaid Saleem - [LinkedIn](https://linkedin.com/in/junaidsaleem-contact)
