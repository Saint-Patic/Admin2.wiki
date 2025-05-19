# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement. 

### Build et run de l'image:

```
docker run -d -p 8080:80 alexisdemarcq/nginx_swarm:1.0
```

```
docker build -t alexisdemarcq/nginx_swarm:1.0 .
```

### Tests avec `curl` et sur un navigateur:

```
curl http://l2-1.ephec-ti.be:8080
```

![image](https://github.com/user-attachments/assets/584e74d7-d09f-485f-9ae2-ce07cac9327e)

![image](https://github.com/user-attachments/assets/4a8b3b77-379d-4629-9705-6ddcd32ea174)

### Publication de l'image sur dockerHub:

```
docker login
```

```
docker push alexisdemarcq/nginx_swarm:1.0
```

![image](https://github.com/user-attachments/assets/f9f6eb9d-6262-41b5-8f73-f5ea8aeecc09)

### Test depuis le VPS Rare de Mr. Alexis (54.36.181.205):

```
curl 54.36.181.205:8080
```
![image](https://github.com/user-attachments/assets/cc99a731-2e39-42c8-bbe4-399005198568)


![image](https://github.com/user-attachments/assets/6a3ff4c6-4d03-4ceb-9aac-8f3b5e21f899)


# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

## Réponses aux questions

- Comment changer le type d'un node? 
- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 
- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
```
docker service create --name web -p 8080:80 --replicas 2 
```
![image](https://github.com/user-attachments/assets/58813032-bb57-41d1-80b0-aa893818c191)

- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 
- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

```
docker service update --image monuserdockerhub/monimage:2.0 web
```
Stopper docker sur un VPS:

![image](https://github.com/user-attachments/assets/1487ffd0-3f31-4d63-a735-be03727c97a6)



# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

![image](https://github.com/user-attachments/assets/3f38bca3-4772-4a23-9d01-4a25541b6b50)


# 4. Pour aller plus loin

Documentez vos recherches, m anipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

