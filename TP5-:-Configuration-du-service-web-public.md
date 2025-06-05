# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site

_nginx.conf :_

![image](https://github.com/user-attachments/assets/4a3eea4e-78a5-4ba9-9b33-c534a85640ec)

_Dockerfile :_

![image](https://github.com/user-attachments/assets/edb43daa-f337-4541-81e2-a30ec3ac493a)

![image](https://github.com/user-attachments/assets/b170ef12-0bc2-43a0-90c3-1d023a055afb)


- le Virtual Hosting

_nginx.conf :_

![image](https://github.com/user-attachments/assets/343f7949-3e88-4443-a465-7c63b617f510)

_Dockerfile :_

![image](https://github.com/user-attachments/assets/4f0c5c4f-c48f-4d67-924e-3976a2ab44e4)

_fichier de zone :_

![image](https://github.com/user-attachments/assets/f3ff1c18-54bf-4026-a62e-3f2415f2a116)

![image](https://github.com/user-attachments/assets/dccfc957-e699-4459-95b9-f944b1c6e7e6)

- la configuration des logs. 
_nginx.conf :_

![image](https://github.com/user-attachments/assets/c2bb7a82-0b3b-436c-9b7f-60c28a7e5601)

![image](https://github.com/user-attachments/assets/a2f74188-718d-4981-8251-8cd5cb8f5cd5)

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  

![image](https://github.com/user-attachments/assets/7c762d61-bee2-4ff9-b366-6911d685e19a)

![image](https://github.com/user-attachments/assets/43c42e1d-0ae3-4fd4-bbe8-47145413a536)

![image](https://github.com/user-attachments/assets/cfcc4e36-7ab3-476c-a2e2-6a88d63561d1)

![image](https://github.com/user-attachments/assets/e5ec23e2-dbdc-42a8-8882-db5172025388)



- Rédigez une procédure de validation et les scenarii qu'elle comporte. 

1. Accès à la page d'accueil statique :
www.l2-1.ephec-ti.be
→ Résultat attendu : Affichage correct de la page HTML statique.

1. Accès à la page dynamique :
www.l2-1.ephec-ti.be/product.php
→ Résultat attendu : Affichage dynamique d'un tableau avec les produits issus de la base de données MariaDB.

1. Accès au deuxième site statique :
blog.l2-1.ephec-ti.be
→ Résultat attendu : Affichage correct du site blog.
 
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 

www.l2-1.ephec-ti.be

![image](https://github.com/user-attachments/assets/638cd3d5-afaa-4016-a65e-045745a38d9c)

www.l2-1.ephec-ti.be/product

![image](https://github.com/user-attachments/assets/504b4642-c794-4e3d-8a9a-17c862a1fe09)

blog.l2-1.ephec-ti.be

![image](https://github.com/user-attachments/assets/8000c528-80b9-4a5b-a432-497f436ba156)

- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  

```
services:
  dns:
    build: .
    container_name: dns
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    restart: "no"
  web:
    build: www
    container_name: www
    ports:
      - "80:80/tcp"
      - "443:443/tcp"
    restart: "no"
    volumes:
      - ./www:/var/www/html/www
      - ./mail:/var/www/html/mail
      - ./certificate:/etc/ssl/certs
      - ./certificate:/etc/ssl/private
      - /etc/letsencrypt:/etc/letsencrypt
    depends_on:
      - php
    networks:
      - dmz_net
  php:
    build: php
    container_name: php
    restart: "no"
    volumes:
      - ./www:/var/www/html/www
    networks:
      - dmz_net
      - db_net
    depends_on:
      - db
    env_file:
      - db.env
  db:
    image: mariadb:latest
    env_file:
      - db.env
      - db/root.env
    volumes:
      - maria-db:/var/lib/mysql
      - ./woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
      - ./my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf

    networks:
      - db_net

volumes:
  maria-db:
networks:
  dmz_net:
  db_net:
```




