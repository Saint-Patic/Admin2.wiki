# TP7 : Sécurisation du service mail

Noms des auteurs :  DEMARCQ Alexis, HENRARD Quentin et LEMAIRE Nathan
Date de réalisation : 17/04/2025

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  
- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 
- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

![image](https://github.com/user-attachments/assets/659add6a-1d0a-4e9e-b060-abf3fa9a5e07)

On a créer les deux fichiers demandés :

![image](https://github.com/user-attachments/assets/de3e39ce-2976-4175-aacc-be406d4ba448)

Modification des volumes du fichier compose pour inclure le certificat et modification de la variable SSL_TYPE:

![image](https://github.com/user-attachments/assets/f7c72971-8a8f-42cd-85d7-15accaf5fddb)

![image](https://github.com/user-attachments/assets/32e89df8-e8a6-4e3d-8892-4b42f17d9d2c)

Création des différents users et alias :

![image](https://github.com/user-attachments/assets/1697a803-97f5-47ed-93d0-6fbe5b180845)

Configuration de Thunderbird pour les deux users :

![image](https://github.com/user-attachments/assets/8b67be76-74d0-4b86-b7ab-9d808bcdf654)
![image](https://github.com/user-attachments/assets/9c0e081a-075d-4ebd-a944-a96ecae777e4)

Tests envoi de mails :

![image](https://github.com/user-attachments/assets/ff864d5d-b324-4105-b496-ef364f0e0293)

![image](https://github.com/user-attachments/assets/1eb1281e-dcb9-412f-a669-b7c5a4d120b4)

![image](https://github.com/user-attachments/assets/39c72ca5-f205-4f2d-9531-6b3f34cbe0f5)

![image](https://github.com/user-attachments/assets/782f4ee7-5630-4f1a-966d-5ff709a77122)


### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 

Les utilisateurs se trouvent dans un fichier dans le container mail :

![image](https://github.com/user-attachments/assets/aeea6e3a-9b89-4d84-a4c7-7ff449765ac2)

2. Quel est le format de mailbox utilisé?  

Il s'agit de maildir dans notre cas :

![image](https://github.com/user-attachments/assets/b358e1d1-ddeb-4b36-8fcb-37cfcb729688)

# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  