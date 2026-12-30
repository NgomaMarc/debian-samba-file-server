## Projet 01 – Déploiement d'un serveur de fichiers centralisé avec Samba

Domaine : Administration système Linux et réseau  
Système serveur : Debian 12 / 13
Poste client : Windows 10  
Service : Samba (SMB/CIFS)  
Statut : Projet réalisé et testé

## 1. Présentation du projet

Ce projet consiste à déployer un serveur de fichiers centralisé sous Debian 12 à l'aide du service Samba, afin de permettre aux utilisateurs Windows 10 d'accéder aux ressources partagées sur le réseau local.

L'infrastructure a été conçue pour une entreprise disposant de plusieurs services : Comptabilité, Ressources humaines et Direction.

## 2. Objectifs

- Centraliser les documents de l'entreprise.
- Créer et administrer les utilisateurs et groupes Linux.
- Organiser les espaces de stockage par département.
- Contrôler les accès aux dossiers partagés.
- Permettre l'accès aux ressources depuis Windows 10.
- Sécuriser les partages grâce à l'authentification des utilisateurs.

## 3. Architecture technique

| Équipement |        Rôle         |
| Debian 12  | Serveur de fichiers |
| Windows 10 |    Poste client     |
| Samba      | Service de partage réseau |
| VMware / réseau local | Environnement de laboratoire |

## 4. Organisation des ressources

Trois espaces de partage ont été mis en place :

- Comptabilité
- Ressources humaines (RH)
- Direction

Chaque espace est associé à un groupe Linux correspondant.

## 5. Technologies et outils utilisés

- Debian GNU/Linux 12
- Samba
- SMB/CIFS
- Windows 10
- VMware Workstation
- Gestion des utilisateurs et groupes Linux
- Permissions Linux : chmod et chown
- Configuration des services avec systemctl

## 6. Sécurité et gestion des permissions

Les mécanismes suivants ont été mis en place :

- Création des utilisateurs Linux.
- Création des groupes correspondant aux départements.
- Association des utilisateurs à leurs groupes principaux.
- Création des comptes d'authentification Samba.
- Attribution des propriétaires et groupes aux répertoires.
- Configuration des permissions Linux.
- Restriction des accès avec la directive `valid users`.
- Désactivation de l'accès invité avec `guest ok = no`.

## 7. Tests et validation

Les tests suivants ont été effectués :

- Vérification de la connectivité entre Debian et Windows 10.
- Vérification du fonctionnement du service Samba.
- Vérification de la configuration avec `testparm`.
- Authentification des utilisateurs depuis Windows 10.
- Accès aux dossiers partagés depuis l'explorateur Windows.
- Création de dossiers et de fichiers.
- Vérification des restrictions d'accès entre les départements.

## 8. Bénéfices pour l'entreprise

- Centralisation des documents professionnels.
- Amélioration de la collaboration entre employés.
- Contrôle des accès aux informations sensibles.
- Administration simplifiée des ressources partagées.
- Réduction des accès non autorisés aux documents.

## 9. Compétences développées

- Administration système Debian 12.
- Installation et configuration de Samba.
- Gestion des utilisateurs et groupes Linux.
- Gestion des permissions et droits d'accès.
- Administration des partages réseau.
- Interopérabilité entre Linux et Windows.

## 10. Auteur
## NGomaMarc
Projet personnel réalisé dans le cadre de mon apprentissage pratique en administration système et réseau.

## Portfolio technique : GitHub  
## Environnement de réalisation : Debian 12 et Windows 10.
