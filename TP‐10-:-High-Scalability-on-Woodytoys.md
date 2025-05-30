# TP10 : High Scalability on Woodytoys

Noms des auteurs :  Mr. Demarcq Alexis, Mr. Lemaire Nathan et Mr. Henrard Quentin
Date de réalisation : 29/05/2025

# 1. Micro-services

**Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.**  

Au lieu de n'avoir qu'une seule API, on décide de la séparer en 3 API distinctes, une pour chaque micro-service (product, misc et order).

![image](https://github.com/user-attachments/assets/1b7a97cc-0959-4de6-9f42-ddb028113e6e)

- **Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?**

Il a fallu créer de nouveau dossier pour chaque API:

![image](https://github.com/user-attachments/assets/70338c7e-bda2-4b4f-a03e-fa7075dd2c94)

Chaque dossier est structurer de la manière suivante (Dockerfile, main.py, requirements.txt et woody.py):

![image](https://github.com/user-attachments/assets/f7eeb38a-a6f6-4cab-b790-db173292a994)

docker-compose.yml modifier également:

```
  api_misc:
    image: alexisdemarcq/woody_api_misc
    restart: always
    networks:
      woody_net:
        aliases:
          - api_misc
    deploy:
      replicas: 1

  api_order:
    image: alexisdemarcq/woody_api_orders
    restart: always
    networks:
      woody_net:
        aliases:
          - api_orders
    deploy:
      replicas: 1

  api_products:
    image: alexisdemarcq/woody_api_products
    restart: always
    networks:
      woody_net:
        aliases:
          - api_products
    deploy:
      replicas: 1
```

- **Qu'avez-vous changé dans votre configuration nginx?**

On a rajouté des `location` pour chaque API. On a également modifier celle de l'API avant la séparation en trois parties pour qu'elle redirige vers celle de `api_misc`. Sinon on peut également la supprimer, les deux fonctionnent.

```
  location /api/misc {
    proxy_pass http://api_misc:5000/;
  }
  location /api/orders {
    proxy_pass http://api_orders:5000/;
  }
  location /api/products {
    proxy_pass http://api_products:5000/;
  }

  location /api/ {
    proxy_pass http://api_misc:5000/;
  }
```


# 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma. 

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 
 - Expliquez votre procédure de validation de votre API Gateway. 
 