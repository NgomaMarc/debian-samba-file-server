# Architecture réseau – Projet Samba

## 1. Présentation

L'infrastructure repose sur un serveur Debian 12 qui héberge le service Samba et un poste client Windows 10 qui accède aux ressources partagées.

Les deux machines communiquent à travers un réseau local privé.

## 2. Composants de l'infrastructure

| Équipement | Fonction |
| Debian 12  | Serveur central de fichiers |
| Samba      | Service de partage réseau |
| Windows 10 | Poste de travail client |
| Réseau local | Communication entre les équipements |

## 3. Organisation des services

Trois départements disposent de leurs propres espaces de stockage :

- Comptabilité
- Ressources humaines
- Direction

Chaque département possède un groupe Linux dédié.

## 4. Gestion des accès

L'authentification est assurée par Samba à partir des comptes utilisateurs créés sur Debian.

Les restrictions d'accès reposent sur :

- Les groupes Linux.
- Les permissions des répertoires.
- Les paramètres de partage Samba.
- L'authentification individuelle.

## 5. Fonctionnement général

1. L'utilisateur démarre son poste Windows 10.
2. Il accède au serveur Debian depuis l'explorateur Windows.
3. Il fournit ses identifiants Samba.
4. Samba vérifie son identité.
5. Les permissions Linux déterminent les opérations autorisées.
6. L'utilisateur travaille dans l'espace de stockage de son département.

## 6. Résultat

Une infrastructure centralisée permettant le partage des documents entre les utilisateurs autorisés, tout en séparant les ressources des différents départements.
