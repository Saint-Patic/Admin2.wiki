# TP9 :  High Throughput on Woodytoys

Noms des auteurs :  Mr. Demarcq Alexis, Mr. Lemaire Nathan et Mr. Henrard Quentin

Date de réalisation : 22/05/2025


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build` ne convient pas dans le contexte Docker Swarm.

Swarm utilse des images déjà construite pour ses services. Il faut avoir au préalable les avoir publiées sur DockerHub. La directive `build` construit une image à partir de fichiers mais cela ne fonctionne qu'en local. Si il y a une panne d'un VPS où le service tourne, il ne pourra être transféré et relancer sur un autre VPS, seul swarm le permet. 
 
- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

![image](https://github.com/user-attachments/assets/a836afce-44d4-44c1-8a6e-4cc14fdd174f)<figcaption><small>Stack Woodytoys</small></figcaption>

L'utilisateur va envoyer des requêtes HTTP avec son navigateur, c'est `nginx` qui va les recevoir et les traiter vu qu'ici il sert de frontend. Si les requêtes concernent uniquement des données statiques, c'est `nginx` lui-même qui va répondre.

Si les requêtes concernent des données dynamiques, il va alors relayer à `Flask` qui lui va interagir avec la DB. Une fois les données récupérées et traiter, `Flask` va transmettre le résultat à `nginx` qui va pouvoir l'envoyé au à l'utilisateur.

## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 

Il faut adapter le `docker-compose.yml` pour qu'il utilise des `images` plutôt que des `build`

```
version: "3.9"

services:
  db:
    image: alexisdemarcq/woody_database
    cap_add:
      - SYS_NICE
    #restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    image: alexisdemarcq/woody_api
    #restart: always
    links:
      - "db"

  front:
    image: alexisdemarcq/woody_front

  reverse:
    image: alexisdemarcq/woody_rp
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
```

- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 

L'image est trèèèèèèèèèèèèèès longue à charger, elle prend plus de 16sec. Ce qui est ENORME!!! (Merci Jamy ;) )

![image](https://github.com/user-attachments/assets/1b866be4-47aa-49b0-9d03-c88143bd17d3)

- Documentez votre campagne de mesure

Test avec la commande `time wget -r` et 1 replica pour chaque service:

![image](https://github.com/user-attachments/assets/543467ba-f8af-4fa2-9590-1e3f672d86d1)

Test avec la commande `time wget -r` et 3 replica pour chaque service:

![image](https://github.com/user-attachments/assets/306f2390-e9d7-4feb-bd7b-96973cd34e97)


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

Le fait d'augmenter le nombre de replica ne permet même pas de gagner 1 seconde. Donc ce n'est pas la meilleure des solutions.

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

En complément des réplicas, on peut améliorer les performances de Docker Swarm en ajoutant des healthchecks pour l’API, afin de vérifier automatiquement son bon fonctionnement, ainsi que des contraintes de placement pour garantir que la base de données s’exécute sur un nœud adapté ce qui renforce la stabilité du système.

# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis

On rajoute un service `Redis` dans le docker-compose.yml:

```
  redis:
    image: redis:latest
    networks:
      - woody_net
    deploy:
      replicas: 3
```

Fichier api/main.py, section requête `heavy` modifiés:


```
import uuid
from datetime import datetime

from flask import Flask, request
from flask_cors import CORS

import redis

import woody

app = Flask('my_api')
cors = CORS(app)

redis_db = redis.Redis(host='redis', port=6379, db=0)


@app.get('/api/ping')
def ping():
    return 'ping'


# ### 1. Misc service ### (note: la traduction de miscellaneous est 'divers'
@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'


@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    name = request.args.get('name')
    if not name:
        return 'Missing parameter: name', 400

    cache_key = f"heavy:{name}"
    cached_value = redis_db.get(cache_key)

    if cached_value:
        result = cached_value.decode('utf-8')
        source = 'cache'
    else:
        result = woody.make_some_heavy_computation(name)
        redis_db.setex(cache_key, 60, result)
        source = 'computed'

    return f'{datetime.now()} ({source}): {result}'
```

- Documentez les mesures de performances obtenues après cette modification. 

Si on effectue une requête déjà effectuée auparavant, le temps de réponse devient extrêmement court. 

- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

Celà prenais 5sec pour la réquête heavy:

![image](https://github.com/user-attachments/assets/e5d49aca-2b75-4ba3-af1d-292699c769e7)

Il ne faut plus que 31ms mtn !!!

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web

J'ai utiliser la doc qui se trouve directement sur le site gcore: https://gcore.com/docs/cdn/cdn-resource-options/general/create-and-set-a-custom-domain-for-the-content-delivery-via-cdn

- Documentez les mesures de performances obtenues après cette modification. 

Le chargement de l'image passe de 16 sec à 0,5 sec, ce qui est un gain de temps ENORME!!! (Jamy on t'aime <3)

![image](https://github.com/user-attachments/assets/bca65503-0b0f-4b94-9b91-7261c232a42f)

![énorme-jamy](https://github.com/user-attachments/assets/adb4452f-68cb-4932-9091-3073e95c02ea)

- Analysez les résultats obtenus.  

Bah il me semble que c'est mieux d'avoir un site qui charge en 0,5 sec plutôt qu'en 16 :)

# 4. Database

* Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)

Pour améliorer les performances, on utilise une réplication de base de données : une base principale gère les écritures, tandis qu’une réplique s’occupe des lectures. Cela permet de répartir la charge, d'accélérer les requêtes de lecture, tout en gardant les écritures centralisées.

Par exemple celle ci:
![image](https://github.com/user-attachments/assets/c483dd67-4fbd-49e0-8ac6-c25238d4120d)