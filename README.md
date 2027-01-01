<p align="center">
  <img src="captures/README Infographique Samba Debian 12"
       alt="Projet Samba Debian 12"
       width="100%">
</p>

# Projet 01 – Déploiement d'un serveur de fichiers centralisé avec Samba

## 1. Présentation du projet

Déploiement d'un serveur de fichiers centralisé sous Debian 12 avec Samba (SMB/CIFS), permettant à plusieurs utilisateurs Windows 10 d'accéder à des ressources partagées sur un réseau local.

L'objectif est de mettre en place une infrastructure de partage de fichiers organisée par département, avec une gestion des utilisateurs, des groupes et des permissions d'accès.

## 2. Environnement technique

- Serveur : Debian 12
- Client : Windows 10
- Virtualisation : VMware Workstation
- Service : Samba (SMB/CIFS)
- Réseau : LAN privé
- Adresse IP du serveur : 192.168.10.20

## 3. Architecture des partages

Trois départements sont concernés :

- Comptabilité
- Ressources humaines (RH)
- Direction

Chaque département dispose de son propre dossier partagé et d'un contrôle d'accès basé sur les utilisateurs et les groupes Linux/Samba.

## 4. Travaux réalisés

- Installation et configuration du service Samba.
- Configuration du fichier `/etc/samba/smb.conf`.
- Création des utilisateurs et groupes Linux.
- Gestion des comptes utilisateurs Samba.
- Création des répertoires partagés.
- Configuration des permissions Linux.
- Restriction des accès selon les groupes autorisés.
- Vérification de la configuration avec `testparm`.
- Vérification du service Samba.
- Tests de connexion et de partage depuis Windows 10.

## 5. Résultats obtenus

Le serveur Samba fonctionne correctement.

Les utilisateurs autorisés peuvent accéder aux ressources partagées depuis l'explorateur de fichiers Windows 10, selon les permissions définies.

Les tests de création et de manipulation de fichiers ont été réalisés.

## 6. Documentation et preuves techniques

Les captures d'écran du déploiement et des tests sont disponibles dans le dossier `captures/`.

La documentation complémentaire est disponible dans le dossier `documentation/`.

## 7. Compétences développées

- Administration système Linux Debian.
- Administration des utilisateurs et groupes.
- Gestion des permissions Linux.
- Administration du service Samba.
- Partage de fichiers en réseau.
- Diagnostic et dépannage réseau.
- Gestion des accès aux ressources partagées.

## 8. Illustrations du projet

### Configuration réseau du serveur Debian

![Configuration réseau](captures/01-Configuration-reseau-debian.PNG)

### Démarrage du service Samba

![Service Samba](captures/02-service-samba.png.PNG)

### Vérification de la configuration Samba

![Testparm 1](captures/03-Resultat%20de%20testparm-1er-capture.PNG)

![Testparm 2](captures/04-Resultat%20de%20testpar-2eme-capture.PNG)

### Configuration des partages

![Partages Samba](captures/05-Configurations%20des%20partages%20les%20sections%20Compta%20RH%20et%20Direction.PNG)

### Gestion des utilisateurs Samba

![Utilisateurs Samba](captures/06-Utilisateurs%20Samba.PNG)

### Gestion des permissions Linux

![Permissions Linux](captures/07-Dossiers%20et%20permissions%20Linux.PNG)

### Accès depuis Windows 10

![Accès Windows 10](captures/08-Accès%20depuis%20Windows%2010%201ere%20captures.PNG)

![Test accès Windows 10](captures/09-Accès%20depuis%20Windows%2010%202eme%20captures.PNG)

**Statut : Projet réalisé et testé.**
