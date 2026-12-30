# Résultats des tests – Projet Samba

## 1. Objectif

Cette documentation présente les différents tests réalisés afin de vérifier le fonctionnement du serveur de fichiers Samba sous Debian 12 et son accessibilité depuis un poste client Windows 10.

## 2. Tests de connectivité réseau

|             Test            | Résultat |
| Ping Debian vers Windows 10 | Réussi |
| Ping Windows 10 vers Debian | Réussi |
| Communication sur le réseau local | Fonctionnelle |

## 3. Tests du service Samba

|           Test               | Résultat |
| Installation de Samba        | Réussie  |
| Vérification de la version   | Réussie  |
| Vérification du service smbd | Réussie  |
| Validation avec testparm     | Réussie  |
| Redémarrage du service       | Réussi   |

## 4. Tests d'authentification

Les comptes utilisateurs suivants ont été créés et configurés dans Samba :

- Yvon
- Martin
- Olivier
- Directeur

Les connexions ont été testées depuis le poste Windows 10 avec les identifiants correspondants.

## 5. Tests des partages réseau

Les trois espaces de stockage ont été configurés :

- Comptabilité
- Ressources humaines
- Direction

Les accès ont été testés depuis l'explorateur de fichiers Windows 10.

## 6. Tests de manipulation des fichiers

Les opérations suivantes ont été réalisées :

- Accès aux dossiers partagés.
- Création de dossiers.
- Création de fichiers.
- Vérification des droits d'accès.
- Vérification des restrictions entre les départements.

## 7. Conclusion

Les tests ont permis de valider le fonctionnement de l'infrastructure de partage de fichiers entre Debian 12 et Windows 10.

Le serveur Samba assure la centralisation des ressources et le contrôle des accès selon l'organisation des services de l'entreprise.
