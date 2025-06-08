# TP7 : Sécurisation du service mail

Noms des auteurs :  DEMARCQ Alexis, HENRARD Quentin et LEMAIRE Nathan
Date de réalisation : 17/04/2025

# Lien vers la vidéo de démo

[Vidéo démo TP7](https://youtu.be/hels2AvOmbY?feature=shared)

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

Les ports qui sont ouverts sont le 465 pour SMTP avec SSL/TLS implicite et le 993 pour IMAP

- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ? Le port utilisé est 465 avec TLS implicite
 
	- Même question pour la réception.  Le port utilisé est 993

![image](https://github.com/user-attachments/assets/2e2be824-7146-4619-a39b-5c4e0f8ee30c)

![image](https://github.com/user-attachments/assets/45eb19a2-6cc8-4c6d-a4ac-0856a930a306)


### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape. 

Pour le MX, on constate que le DMARC échoue car il n'est tout simplement pas encore configuré :

![image](https://github.com/user-attachments/assets/7f969837-43ac-4379-bafa-2b2761cd7625)

Pour les deux suivants, on constate que le DNS fonctionne parfaitement et la bonne IP et inversement :

![image](https://github.com/user-attachments/assets/a03ce58e-dc1c-47b3-b0c1-cd0c4a4fc32b)

![image](https://github.com/user-attachments/assets/3a43bcd3-7cd6-409e-9153-51a6b413402e)
 
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  

Ce SPF autorise uniquement les serveurs listés comme MX du domaine à envoyer des mails, et rejette tous les autres (-all).

![image](https://github.com/user-attachments/assets/45243175-3701-4234-9444-773477a7007d)

![image](https://github.com/user-attachments/assets/54e0177b-9944-4671-b259-730562330319)

- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

![image](https://github.com/user-attachments/assets/87212a0f-ad1e-4cb2-bdb9-949e6fddd8af)


### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 

Génération des clés DKIM :

![image](https://github.com/user-attachments/assets/cdd25518-ff96-4bab-9e3a-d0412f8deb09)

On rajoute le RR concernant DKIM :

![image](https://github.com/user-attachments/assets/17bcfb85-8d03-45da-86e6-c2bae4ec712d)

Maintenant, DKIM est bien reconnu :

![image](https://github.com/user-attachments/assets/70ad2c74-c143-458e-bd67-46c2369d064a)

- Validez cette configuration en montrant un en-tête de mail

On peut voir que la signature a est valide :

![image](https://github.com/user-attachments/assets/9c4f2bc4-c3fc-4b40-9032-165b2eefc986)

- Montrez et commentez le résultat de l'analyse DKIM Validator. 

La variable `result` indique que la signature est `pass`, ce qui signifie que la signature DKIM est valide :

![image](https://github.com/user-attachments/assets/1582adc0-7f69-441a-a30a-51f91fbcec4b)

![image](https://github.com/user-attachments/assets/20fe4839-ddbf-4e0e-a347-f01e1bafb8ba)


### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  

On a ajouté le RR après avoir compléter le formulaire DMARC :

![image](https://github.com/user-attachments/assets/a86c99a8-2050-438f-b71f-ba11455979e6)

L’outil MxToolbox renvoie quand même un "erreur" mais qui n'est pas si grave car il s'agit du test par défaut pour le domaine `ephec-ti.be`. Pour corriger ce problème, on pourrait rajouter un RR DMARc pour ce domaine.

![image](https://github.com/user-attachments/assets/cef25e45-d205-414c-bc1e-83de82224077)

- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

Notre score est bas, ce qui signifie qu'il ne le considère pas comme un spam. Pour mieux optimiser, on constate que la signature DKIM est valide mais pas complément, y remédier serait une bonne optimisation.
 
![image](https://github.com/user-attachments/assets/46e4f5da-2c2e-4797-a7ee-96e71ec49c37)

![image](https://github.com/user-attachments/assets/e07708d4-94c8-42f0-8f88-0ea9a668956a)

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  

On a changer la valeur de la variable d’environnement SPAMASSASSIN à 1 et redémarrer le service mail.

![image](https://github.com/user-attachments/assets/d9af13fa-f7a7-46ad-b111-891bd151b201)

- Validez son fonctionnement via la réception d'un email valide

![image](https://github.com/user-attachments/assets/945fa6dd-7c4c-4f92-8d35-2835c836ea38)

- Validez son fonctionnement via la réception d'un email suspect

Le mail est directement apparu dans les courriers indésirables de la boite mail et l'on peut bien voir le score très élevé qui signifie bien que c'est un spam.

![image](https://github.com/user-attachments/assets/a8c5a5d8-e130-4812-b37e-0232a98ce912)


# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  