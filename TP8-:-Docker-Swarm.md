# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement. 

### Build et run de l'image:

```
docker build -t alexisdemarcq/nginx_swarm:1.0 .
```

```
docker run -d -p 8080:80 alexisdemarcq/nginx_swarm:1.0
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

**_Comment changer le type d'un node ?_**

* ```docker node promote <nom_du_node>``` Pour promouvoir un `worker` en `manager`
* ```docker node demote <nom_du_node>``` Pour rétrograder un `manager` en `worker`

**_Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ?_**

* Afficher la liste des nodes
```
docker node ls
``` 
* Voir les détails d'un node
```
docker node inspect <nom_du_node>
``` 
* Pour promouvoir un worker en manager
```
docker node promote <nom_du_node>
``` 
* Pour rétrograder un manager en worker
```
docker node demote <nom_du_node>
``` 
* Supprimer un node du swarm
```
docker node rm <nom_du_node>
``` 

**_Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?_**
```
docker service create --name web -p 8080:80 --replicas 2 
```
```
docker service ps web
```
![image](https://github.com/user-attachments/assets/58813032-bb57-41d1-80b0-aa893818c191)

**_Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ?_**

Le port utilisé, ici 8080, est ouvert sur tous les VPS du cluster grâce au routing mesh, même ceux qui ne sont pas en train d'exécuter le container.

**_Que se passe-t'il si vous stoppez un node ?_**

```
docker service update --image monuserdockerhub/monimage:2.0 web
```
Stopper docker sur un VPS:

![image](https://github.com/user-attachments/assets/1487ffd0-3f31-4d63-a735-be03727c97a6)

**_Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?_**

![image](https://github.com/user-attachments/assets/a043dbee-8da1-40c2-829c-10234292c7a2)

Swarm a réalloué le container sur un autre noeud disponible et opérationnel:

![image](https://github.com/user-attachments/assets/27777540-f975-421c-ac7a-b5d78e0558cb)

# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

On a rajouté deux RR pour les deux autres VPS dans notre fichier de zone:

```
www     IN      A       54.36.182.244
www     IN      A       54.36.181.182
www     IN      A       54.36.181.205
```

On teste avec un ```dig www.l2-1.ephec-ti.be``` et avec des ```ping www.l2-1.ephec-ti.be``` depuis deux VPS différents:

![image](https://github.com/user-attachments/assets/3f38bca3-4772-4a23-9d01-4a25541b6b50)

![image](https://github.com/user-attachments/assets/f8003b38-eed6-4675-9a11-1c9d41bc99cc)

![image](https://github.com/user-attachments/assets/271bc5a2-cea9-4de5-a735-65a47a6f3d20)


# 4. Pour aller plus loin

Documentez vos recherches, m anipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

