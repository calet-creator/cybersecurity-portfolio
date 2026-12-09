# TP 01 — Réinitialisation d'un mot de passe Ubuntu

**Date :** 9 décembre 2026  
**Domaine :** Administration système Linux et cybersécurité  
**Niveau :** Débutant  
**Statut :** Réussi

## 1. Objectifs

- Comprendre le processus de récupération d'un système Linux.
- Identifier les partitions d'un disque.
- Monter un système de fichiers Linux.
- Réinitialiser un mot de passe utilisateur.
- Récupérer l'accès au système sans réinstallation.

## 2. Environnement technique

| Composant | Configuration |
|---|---|
| Système hôte | Windows |
| Hyperviseur | Oracle VirtualBox |
| Système invité | Ubuntu |
| Image ISO de récupération | Ubuntu 26.04.1 LTS |
| RAM de la VM | 8 Go |
| Système de fichiers | ext4 |
| Partition Linux | /dev/sda2 |

## 3. Problématique

À la suite de l'oubli de mon mot de passe Ubuntu, je ne pouvais plus accéder à ma session utilisateur.

Les tentatives d'accès au menu de récupération GRUB n'ayant pas abouti, j'ai utilisé une image ISO Ubuntu pour récupérer l'accès à ma machine virtuelle personnelle.

## 4. Méthodologie

### 4.1. Démarrage en mode Live

- Insertion de l'image ISO dans le lecteur optique virtuel.
- Modification de l'ordre d'amorçage.
- Démarrage en mode « Essayer Ubuntu ».

### 4.2. Identification des partitions

Commande utilisée : `lsblk -f`

Cette commande permet d'afficher les périphériques de stockage, les partitions et leurs systèmes de fichiers.

J'ai identifié la partition `/dev/sda2`, utilisant le système de fichiers ext4.

### 4.3. Montage de la partition

Commande utilisée : `sudo mount /dev/sda2 /mnt`

Cette commande permet d'accéder au système Ubuntu installé depuis l'environnement temporaire.

### 4.4. Identification du compte utilisateur

Commandes utilisées :

- `ls /mnt`
- `ls /mnt/home`

Ces commandes permettent de vérifier l'arborescence du système et d'identifier le répertoire personnel de l'utilisateur.

### 4.5. Accès au système installé

Commande utilisée : `sudo chroot /mnt`

La commande chroot permet de modifier le répertoire racine apparent d'un processus afin d'intervenir dans le système installé.

### 4.6. Réinitialisation du mot de passe

Commande utilisée : `passwd nom_utilisateur`

Un nouveau mot de passe a été défini pour le compte utilisateur.

### 4.7. Redémarrage

Après la réinitialisation, j'ai retrouvé l'accès à ma session Ubuntu.

## 5. Difficultés rencontrées

- Impossible d'accéder au menu GRUB.
- Erreurs de syntaxe dans les commandes Linux.
- Tentative de montage du disque entier au lieu de la partition.
- Difficultés initiales de connexion après la réinitialisation.

Ces difficultés m'ont permis de comprendre l'importance de la syntaxe des commandes et de l'identification correcte des partitions.

## 6. Analyse de cybersécurité

Ce TP montre qu'un accès physique ou un accès au disque virtuel d'un système non chiffré peut permettre de réinitialiser un mot de passe local.

Mesures de protection recommandées :

- Chiffrement du disque avec LUKS.
- Protection de l'accès physique à la machine.
- Sécurisation de l'ordre d'amorçage.
- Utilisation de mots de passe robustes.
- Contrôle des accès à l'hyperviseur.

## 7. Compétences acquises

- Administration système Linux.
- Utilisation du terminal.
- Gestion des partitions et systèmes de fichiers.
- Récupération d'un système.
- Gestion des comptes utilisateurs.
- Diagnostic et résolution d'incidents.
- Documentation technique.

## 8. Conclusion

Ce laboratoire m'a permis de récupérer l'accès à ma machine virtuelle Ubuntu sans réinstaller le système.

J'ai développé mes premières compétences pratiques en administration Linux et compris les enjeux de sécurité liés à l'accès physique et au chiffrement des disques.

Ce TP a été réalisé dans un environnement personnel, contrôlé et autorisé.
