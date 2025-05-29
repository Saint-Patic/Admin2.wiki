# TP10 : High Scalability on Woodytoys

Noms des auteurs :  Mr. Demarcq Alexis, Mr. Lemaire Nathan et Mr. Henrard Quentin
Date de réalisation : 29/05/2025

# 1. Micro-services

**Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.**  

Au lieu de n'avoir qu'une seule API, on décide de la séparer en 3 API distinctes, une pour chaque micro-service (product, misc et order).

![image](https://github.com/user-attachments/assets/1b7a97cc-0959-4de6-9f42-ddb028113e6e)

- Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?



- Qu'avez-vous changé dans votre configuration nginx? 


# 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma. 

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 
 - Expliquez votre procédure de validation de votre API Gateway. 
 