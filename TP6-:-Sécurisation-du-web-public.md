# TP6 : Sécurisation du service web public

Noms des auteurs :  Alexis Demarcq, QUentin Henrard, Nathan Lemaire
Date de réalisation : ....................................

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur.  

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  

![image](https://github.com/user-attachments/assets/a687d01f-e51c-4fb4-8681-d5f729b008eb)

- Etablissez une procédure de validation de l'isolation de la base de données.  

![image](https://github.com/user-attachments/assets/d87e165f-4001-475f-a425-a792d45c6d12)

![image](https://github.com/user-attachments/assets/c51402da-fd5e-4f62-b6ed-7c6c12bee4d4)


## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées
- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 

![image](https://github.com/user-attachments/assets/a65382ef-dbe8-472a-97ad-6c6b65f8597e)

![image](https://github.com/user-attachments/assets/fca1f897-fd52-4338-b7a6-c389c27dc160)

![image](https://github.com/user-attachments/assets/22e7adb8-ed84-4dd6-8fd7-d276f5053e7e)

![image](https://github.com/user-attachments/assets/9567b505-aefd-42dd-8b9b-002c52ea3451)


## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 

![image](https://github.com/user-attachments/assets/85ab3d8b-134f-4cb8-bd73-fba67203d891)


- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.    

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

![image](https://github.com/user-attachments/assets/8940c057-613c-403f-ab4e-fefbf998d613)

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  
![image](https://github.com/user-attachments/assets/429737ea-2a82-4e28-845e-e91325ef5f84)
![image1](https://github.com/user-attachments/assets/fc1b5ebc-2b54-4d9f-8ce7-74a802c056df)

le chemin a changé , les certificats se trouvent dans common/admin2/certificate


{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  

![image3](https://github.com/user-attachments/assets/738613ef-9667-44fd-ba35-c568cf7ae18e)

![image](https://github.com/user-attachments/assets/00acc578-13f4-4e79-974c-c5f3714ef524)

![image](https://github.com/user-attachments/assets/e62a2f58-8364-4927-9c23-2fe310f2c04b)

![image](https://github.com/user-attachments/assets/23ee7eac-a512-425b-b13b-d0d0853b4679)


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 

![image](https://github.com/user-attachments/assets/9720046c-45db-4a43-a5f0-b3b410e05f20)

	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge

![image](https://github.com/user-attachments/assets/09294e21-afa2-43da-8087-4627ee0ab597)

	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 

![image](https://github.com/user-attachments/assets/7b73d8a1-7ce5-4b0b-af0d-43205b773f4d)

	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 

Il est composé de 3 parties :

![image](https://github.com/user-attachments/assets/8f93917b-e10a-4231-92f9-fb5406529ab5)

	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?

Ils sont stockés dans /etc/letsencrypt/live/www.l2-1.ephec-ti.be

>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 

La ligne qui concerne le chemin vers le certificat est gérée par certbot : 

![image](https://github.com/user-attachments/assets/0b9ce379-5738-485f-87b8-ff0869d99c98)

>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur

![image](https://github.com/user-attachments/assets/f37c6f45-996d-4efa-9087-16e5412a740b)

>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 

![image](https://github.com/user-attachments/assets/a2276fbb-619d-4e8c-b90d-ce03cd245930)

>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 

On peut voir que notre site n'est pas encore sécurisé, il va falloir aussi lui générer un certificat :

![image](https://github.com/user-attachments/assets/c677edde-7165-4306-b448-df01b7980c3e)

![image](https://github.com/user-attachments/assets/51b553de-c469-4f17-a712-feea3e4a3d37)

![image](https://github.com/user-attachments/assets/f3b8fb78-7d5f-4f34-af8c-39971c41568e)

![image](https://github.com/user-attachments/assets/f0aea788-3944-4749-8eb9-1c135b9593a9)


## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 

l'étoile (*) devant le domaine montre bien que notre certificat est actif sur nos sites :

![image](https://github.com/user-attachments/assets/eff7be23-bb6e-4e2e-9943-cfb416e719f5)
