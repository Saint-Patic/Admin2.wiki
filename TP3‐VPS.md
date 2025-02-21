# TP3 : Sécurisation des VPS

Noms des auteurs :  Demarcq, Lemaire et Henrard
Date de réalisation : 21 Février 2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation

`sudo apt update && sudo apt upgrade`

- [ ] Modifier le port d'écoute SSH par défaut. 

`sudo nano /etc/ssh/sshd_config`

Il faut modifier la ligne `Port 22` en un autre port situé entre 49152 et 65535
![image](https://github.com/user-attachments/assets/7a33bd48-fbd2-4488-9567-e08097956470)


`sudo systemctl restart sshd`
- [ ] Créer un utilisateur avec des droits restreints

![image](https://github.com/user-attachments/assets/48621447-15a4-472f-b85a-1c242856756c)

![image](https://github.com/user-attachments/assets/8a1ba9ae-51c6-42aa-90a6-87bd6019c42c)

![image](https://github.com/user-attachments/assets/9a927f13-8b76-4b6d-8e4d-8127d95e6685)


- [ ] Désactiver l'accès SSH de l'utilisateur ```root```

![image](https://github.com/user-attachments/assets/95df0190-ac1f-4822-997f-8c6e3cd6a8ee)

![image](https://github.com/user-attachments/assets/c70afc37-81d4-4679-90a2-a8b365de98c6)

- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 