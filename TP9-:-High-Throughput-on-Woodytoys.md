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
- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 
- Documentez votre campagne de mesure


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 
>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))


# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />