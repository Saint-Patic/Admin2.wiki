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

**Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma.** 

Afin de gérer les traitements longs sans bloquer l’API lors de la création d’une commande, nous avons opté pour Redis en mode Pub/Sub. Le service `api_orders` publie un message au format JSON sur le canal orders, contenant l’identifiant de la commande et le nom du produit. En parallèle, le service `api_products` démarre un thread dédié qui reste à l’écoute de ce canal, lit chaque message reçu, effectue la validation lourde avec `woody.make_heavy_validation` et sauvegarde ensuite le résultat via `woody.save_order`.

Service Redis déjà présent dans le docker-compose.yml:

```
redis:
    image: redis:latest
    networks:
      - woody_net
    deploy:
      replicas: 3
```

**Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure.** 

On a pas utilisé RabbitMQ par manque de temps d'apprentissage, on a préféré utilisé Redis par facilité. Pour la config, il a fallu uniquement changer l'appel synchrone de `api_orders` par un asynchrone:

```
def process_order(order_id, order):
    # ...
    # ... do many check and stuff
    redis_db.publish("order", json.dumps({order_id:order_id,order:order}))
```

Et pour `api_products`, ajouter un thread pour l'écoute:

```
def listen_for_orders():
    pubsub = t.pubsub()
    pubsub.subscribe('orders')
    for message in pubsub.listen():
        if message['type'] == 'message':
            data = json.loads(message["data"])
            process_order(data["order_id"],data["order"])
```


# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 
 - Expliquez votre procédure de validation de votre API Gateway. 
 