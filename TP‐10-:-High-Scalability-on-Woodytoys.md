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

 - **Documentez comment vous avez protégé votre API contre une utilisation abusive.** 

Pour éviter les abus sur notre API, nous avons configuré un système de limitation de requêtes dans Nginx. Chaque adresse IP ne peut envoyer que cinq requêtes par seconde. Si cette limite est dépassée, le serveur retourne une erreur `429 Too Many Requests`. Cette protection permet de maintenir la performance du service même en cas de surcharge ou de tentative d’attaque par déni de service.

Ajouter cette ligne de code en haut du fichier de conf de nginx (`default.conf`) en dehors de server:

```
limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;
```

Il faut aussi rajouter ceci dans chaque location:

```
limit_req zone=gateway;
    limit_req_status 429;
```

 - **Expliquez votre procédure de validation de votre API Gateway.** 
 
Pour vérifier le bon fonctionnement de la limitation de débit configurée dans Nginx, deux tests ont été réalisés à l’aide de la commande `curl`. Dans le premier test, dix requêtes sont envoyées avec un intervalle de 0,2 seconde entre chacune. Toutes les réponses retournent un code `HTTP 200`, ce qui indique que le seuil de cinq requêtes par seconde n’a pas été dépassé. 

```
for i in {1..10}; do curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost/api/ping;  sleep 0.2;  done
```

![image](https://github.com/user-attachments/assets/1fa78df6-e5cf-473d-8ff2-c9fd1359a099)

Dans le second test, les mêmes dix requêtes sont envoyées, mais avec seulement 0,1 seconde d’intervalle. Cette fois, certaines réponses renvoient un code `429`, indiquant que la limite a été atteinte. L’alternance entre des réponses `200` et `429` montre que Nginx accepte les requêtes tant que le seuil n’est pas franchi, puis bloque celles qui dépassent la limite. Ces résultats confirment que la configuration de protection contre les abus via limit_req est bien effective.

```
for i in {1..10}; do curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost/api/ping;  sleep 0.1;  done
```

![image](https://github.com/user-attachments/assets/aa9a6064-60a2-4339-a94f-830d745143c0)
 