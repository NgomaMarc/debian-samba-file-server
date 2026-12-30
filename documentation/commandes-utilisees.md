# Commandes utilisées – Projet Samba

## 1. Installation de Samba

sudo apt update
sudo apt install samba smbclient -y

## 2. Vérification du service

samba --version
systemctl status smbd
sudo systemctl enable smbd

## 3. Gestion des groupes Linux

sudo groupadd comptabilite
sudo groupadd rh
sudo groupadd direction

## 4. Gestion des utilisateurs

* création des utilisateurs 
sudo adduser yvon
sudo adduser martin
sudo adduser olivier
sudo adduser directeur

* affectations des utilisateurs à leur groupe principal respectif

sudo usermod -g comptabilite yvon
sudo usermod -g comptabilite martin
sudo usermod -g rh olivier
sudo usermod -g direction directeur

Vérification :

id yvon
id martin
id olivier
id directeur

ou bien le tout en une seul fois : 

sudo useradd -M -s /usr/sbin/nologin -g comptabilite yvon
sudo useradd -M -s /usr/sbin/nologin -g comptabilite martin
sudo useradd -M -s /usr/sbin/nologin -g rh olivier
sudo useradd -M -s /usr/sbin/nologin -g direction directeur

## 5. Création des comptes Samba

sudo smbpasswd -a yvon
sudo smbpasswd -a martin
sudo smbpasswd -a olivier
sudo smbpasswd -a directeur

Vérification :

sudo pdbedit -L

## 6. Gestion des répertoires

Exemple pour le département Comptabilité :

sudo mkdir -p /srv/partages/Comptabilite
sudo chown root:comptabilite /srv/partages/Comptabilite
sudo chmod 2770 /srv/partages/Comptabilite

NB: a faire de même pour tout les autres départements 

## 7. Configuration et validation Samba

Sauvegarde de la configuration :

sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.backup

Vérification :

testparm

Redémarrage :

sudo systemctl restart smbd

## 8. Vérification des partages

smbclient -L localhost -U yvon

## 9. Vérification des permissions


ls -ld /srv/partages/*
ls -la /srv/partages/Comptabilite

## 10. Conclusion

Ces commandes ont permis de déployer le service Samba, de créer les comptes utilisateurs, d'organiser les groupes Linux, de configurer les espaces de stockage et de contrôler les accès aux ressources partagées.
