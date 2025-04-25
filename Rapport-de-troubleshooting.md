# 1. Bug report

## Description du bug

Le container www redémarrait en boucle. En analysant les logs, nous avons constaté que le serveur refusait de démarrer à cause de l’absence des certificats TLS nécessaires à la configuration HTTPS.

Ce bug se produisait dès que l’on tentait de lancer le service avec `docker compose up` sur une machine où les certificats TLS n'étaient plus présents dans le répertoire /etc/letsencrypt/live/.

## Résultat attendu

![Image](https://github.com/user-attachments/assets/86f41121-9aa9-43a0-8915-2cfa4087526d)

## Résultat obtenu (bug) + logs

On a utilisé les logs et la commande `docker ps` pour constater que le container www n'arrêtait pas de restart

![Image](https://github.com/user-attachments/assets/fe2da131-64e4-417f-ae86-046d41c4e544)

![Image](https://github.com/user-attachments/assets/e44d5217-b6f3-4648-a20e-1af7beed5744)

## Schéma réseau

![Image](https://github.com/user-attachments/assets/eb7f75dc-960a-4360-8f5e-d232e4062972)

## Logiciels utilisés

Docker version 28.0.0, build f9ced58

Docker Compose version v2.33.0

nginx version: nginx/1.27.4

certbot 2.1.0

## Config nginx.conf (minimalist)

<pre>
events {
}

http {
        log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
                        '"$request" $body_bytes_sent';
    access_log /dev/stdout log_per_virtualhost;
    error_log /dev/stderr;

    server {
        listen 80;
        server_name www.l2-1.ephec-ti.be;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        server_name www.l2-1.ephec-ti.be;

        ssl_certificate /etc/letsencrypt/live/www.l2-1.ephec-ti.be/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/www.l2-1.ephec-ti.be/privkey.pem;

        index index.html;
        root /var/www/html/www/;

        location ~* \.php$ {
                fastcgi_pass php:9000;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
</pre>

## Config docker-compose.yml (minimalist)

<pre>
services:
  web:
    build: www
    container_name: www
    ports:
      - "80:80/tcp"
      - "443:443/tcp"
    restart: unless-stopped
    volumes:
      - ./www:/var/www/html/www
      - ./certificate:/etc/ssl/certs
      - ./certificate:/etc/ssl/private
      - /etc/letsencrypt:/etc/letsencrypt
    depends_on:
      - php
    networks:
      - dmz_net
</pre>

# 2. Analyse du problème

Dans cette section, vous listez systématiquement tous les symptômes collectés.  Pour chaque étape, vous donnez, brièvement mais précisément : 
- la commande ou l'outil utilisé, et dans quel contexte (machine source et machine cible notamment)
- le résultat obtenu  (screenshot)
- la conclusion que vous tirez de cette étape d'analyse

## Premier symptôme : Container www redémarre en boucle
- Commande : `docker ps -a` sur notre VPS
- Résultat obtenu : ![Image](https://github.com/user-attachments/assets/fe2da131-64e4-417f-ae86-046d41c4e544)

- Conclusions : Le container n'arrive pas à démarrer et ce met à redémarrer à l'infini
  
## Second symptome : Logs du container
- Commande : `docker logs www`
- Résultat obtenu : ![Image](https://github.com/user-attachments/assets/e44d5217-b6f3-4648-a20e-1af7beed5744)

- Conclusions : Le container n'arrive pas à démarrer car les certificats sont manquants à l’emplacement souhaités `/etc/letsencrypt/live/www.l2-1.ephec-ti.be/`

## Troisième symptome : Vérif de l'arborescence
- Commande : `ls -l /etc/letsencrypt/live/www.l2-1.ephec-ti.be/`
- Résultat obtenu : Le répertoire est vide
- Conclusions : Les certificats sont absents probablement par mauvaise manip

# 3. Explication du problème 
Détaillez ici ce qui posait problème  : 
- Le bug en lui-même : ligne de config erronnée, opération non effectuée, ... 

Nginx est configuré pour utiliser HTTPS avec des certificats TLS qui ne sont pas présents dans le répertoire `/etc/letsencrypt/live/www.l2-1.ephec-ti.be/`. Lors du démarrage, l’absence de ces fichiers déclenche une erreur dans Nginx, ce qui fait planter le container immédiatement. On a mis en paramètre du docker `restart: unless-stopped`, ce qui relance automatiquement le container, créant une boucle infinie. Depuis, on a eu un problème qui faisait crash le VPS à cause d'un bouclage infini. Monsieur Dubruille nous a donc conseillé de l'enlever.

- L'explication : pourquoi cette erreur a mené aux symptômes observés.  

Nginx ne peut pas démarrer sans les certificats si la section HTTPS est activée. Le container Docker ne pouvant pas maintenir le service actif, il est redémarré en boucle.

# 4. Correction du bug
Donner les étapes pour corriger le bug. 

On peut régler le problème de deux manières, soit en revenant à l'étape précédente en utilisant les certificats auto signés soit en regénérant de nouveaux certificats avec Certbot.

## 1ère solution (temporaire)

![image](https://github.com/user-attachments/assets/a894659c-84fb-432b-904c-082f906af71a)

## 2ème solution (meilleure et sécurisée)

Régénérer les certificats TLS avec Certbot :

`certbot --nginx -d www.l2-1.ephec-ti.be`

S’assurer que le dossier /etc/letsencrypt/live/www.l2-1.ephec-ti.be/ contient bien fullchain.pem et privkey.pem avec la commande `ls -l /etc/letsencrypt/live/www.l2-1.ephec-ti.be/`. Redémarrer ensuite le container une fois les certificats restaurés

# 5. Validation

## Procédure
Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.  
1.  `ls -l /etc/letsencrypt/live/www.l2-1.ephec-ti.be/`

**Résultat attendu :** présence des fichiers fullchain.pem et privkey.pem

2. `docker compose up -d`

**Résultat attendu :** container www passe en statut "Up"

3. `curl -I https://www.l2-1.ephec-ti.be`

**Résultat attendu :** réponse `HTTP/2 200 OK` avec certificat valide

4. `docker logs www`

**Résultat attendu :** plus d'erreurs liées à TLS

## Vérification
- Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu.

`docker ps -a`

![Image](https://github.com/user-attachments/assets/86f41121-9aa9-43a0-8915-2cfa4087526d)

Certificat accepté par le navigateur

![image](https://github.com/user-attachments/assets/f37c6f45-996d-4efa-9087-16e5412a740b)