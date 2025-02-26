# TP3 : Sécurisation des VPS

Noms des auteurs :  Demarcq, Lemaire et Henrard
Date de réalisation : 21 Février 2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [x] Mettre à jour le système d'exploitation

`sudo apt update && sudo apt upgrade`

- [x] Modifier le port d'écoute SSH par défaut. 

`sudo nano /etc/ssh/sshd_config`

Il faut modifier la ligne `Port 22` en un autre port situé entre 49152 et 65535
![image](https://github.com/user-attachments/assets/7a33bd48-fbd2-4488-9567-e08097956470)


`sudo systemctl restart sshd`
- [x] Créer un utilisateur avec des droits restreints

![image](https://github.com/user-attachments/assets/48621447-15a4-472f-b85a-1c242856756c)

![image](https://github.com/user-attachments/assets/8a1ba9ae-51c6-42aa-90a6-87bd6019c42c)

![image](https://github.com/user-attachments/assets/9a927f13-8b76-4b6d-8e4d-8127d95e6685)


- [x] Désactiver l'accès SSH de l'utilisateur ```root```

![image](https://github.com/user-attachments/assets/95df0190-ac1f-4822-997f-8c6e3cd6a8ee)

![image](https://github.com/user-attachments/assets/c70afc37-81d4-4679-90a2-a8b365de98c6)

- [x] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

1. installer le pare feu: `sudo apt-get install iptables`
2. pour n'autoriser que le trafic SSH, on utilise la commande `sudo iptables -A INPUT -p tcp --dport x -j ACCEPT` (_x_ est le numéro de port ssh défini plus tôt)
3. sauver les réglages : `sudo -s iptables-save -c`
4. redémarrer le système : `sudo systemctl restart fail2ban`
- [x] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
1. installer fail2ba, : `sudo apt install fail2ban`
2. copier le fichier jail et le modifier : `sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local` puis `sudo nano /etc/fail2ban/jail.local`
3. modifier le nombre d'essai de mot de passe et le temps de ban s'il y a trop d'essais incorrects. La zone a modifié se trouve dans le bas du fichier. 
<img width="392" alt="image" src="https://github.com/user-attachments/assets/3278275e-2b9c-425a-8585-6081d6bf9929" />
Dans cet exemple, si une tentative de connexion SSH échoue trois fois en cinq minutes, la période d’interdiction des IP sera de 30 minutes.
4. relancer le système : `sudo systemctl restart fail2ban`-> `sudo systemctl status fail2ban`

## 2. Mise en place de l'authentification SSH par clé
Indiquez si cette étape est mise en place, et documentez vos commandes.
Cette partie a été implémentée sur Windows, les commandes sont donc différente de la version linux. 
Aussi, la clé et la config implémentée dans mon VPS n'est pas celle de l'exemple. J'avais déjà implémenté tout cela dans mon TP3 mais ne l'avais pas documenté.
 
![image](https://github.com/user-attachments/assets/00eded03-918a-4413-a57f-ee8133bec5fc)
Le nom par défaut d'une clé, si pas spécifié, est id_méthode-de-cryptage donc dans ce cas ci id_ed25519
Création d'une clé de sécurité SSH avec la méthode de cryptage "ed25519" qui est plus sure que la méthode rsa
Sélection du fichier ou stocker la clé (par défaut dans le .ssh pour windows) et sélection d'un mot de passe pour sécuriser l'accès a la clé.

 
![image](https://github.com/user-attachments/assets/9660cacd-2b7d-41ce-b6e1-ca15c24adc37)
Commande "more" afin de pouvoir lire l'intérieur du fichier et avoir accès a la clé.
On copie - colle la clé afin de pouvoir l'insérer dans un fichier config, présent aussi dans .ssh
Si le fichier config existe, on y ajoute la configuration de connexion de notre serveur ssh, sinon, il faut le créer (Attention a ne pas lui donner d'extensions comme .Txt par exemple) et le mettre sous le bon format.
![image](https://github.com/user-attachments/assets/f13c0cbf-bd6f-494e-974d-40e236a7b80b)
 Pour cela, ouvrir le fichier config dans un éditeur de texte (ici VSCODE) et lui appliquer les paramètres suivants : 
![image](https://github.com/user-attachments/assets/3a21e6f5-36d8-4c90-892e-5208e73f79b2)
"UTF-8" et espacement format "LF"
Le fichier de configuration de connexion devrait ressembler a cela : 
![image](https://github.com/user-attachments/assets/c94fc2c6-3058-40b3-8c48-397db202931e)
(Il s'agit ici d'un fichier de configuration exemple car j'en avais déjà un pour mon VPS)

Si tout fonctionne correctement, il devrait être possible de se connecter a son VPS via le nom de connexion mis dans le fichier config en utilisant : 
ssh le_nom_de_host donc ici la commande serait " ssh VPS-ExempleTP3 "
il utilisera la clé renseigner dans le champ IdentityFile

Exemple avec mon propre VPS : 

![image](https://github.com/user-attachments/assets/5e64dcf1-a2ee-43e8-b635-5bbc64864227)


## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 