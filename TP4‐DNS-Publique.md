# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Henrard Quentin / Nathan Lemaire / Demarcq Alexis
Date de réalisation : 28/02/25 et 04/06/25

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS


Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. 
Groupe 2TL2-1 : ```l2-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

On a notre dossier `admin2` qui contient tout nos dossiers et fichiers. En ce qui concerne notre dns, on a pas encore fait de dossier spécifique. Donc, tout nos fichiers se trouvent directement dans `admin2`. Ce n'est pas le meilleur mais on le changera à l'avenir. Nous avons aussi un dossier `www` qui contient tout les fichiers nécessaires au bon fonctionnement de notre site statique.

```
admin2
├── Dockerfile
├── containerBind.sh
├── containerMount.sh
├── docker-compose.yml
├── l2-1.zone
├── named.conf
└── www
    ├── Dockerfile
    ├── blog
    ├── etc
    ├── index.html
    ├── nginx.conf
    └── product.php
```

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

Le wiki et le repository seront divisés en bloc représentant chaque tp. 

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 

La configuration de notre dns se fait via `named.conf` et les fichiers de zone, avec Docker et `docker-compose.yml` pour le déploiement.

### Nom de domaine 
```l2-1.ephec-ti.be```

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions. 

Apres avoir kill le processus sur le port 53 du vps, nous avons pu mapper le container bind sur le port 53 du vps. Le résultat ressemble a cela : 
![image](https://github.com/user-attachments/assets/b4002ab1-9757-4f87-bd0f-1c73cdc0b8bd)


### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 

Interdiction de la récursion et de la mise en cache:

```
allow-query-cache { none; };
recursion no;
```

Requêtes acceptées depuis tout l’Internet (nous souhaitons définir une zone publique):

```
allow-query { any; };
```

Définition du serveur en tant que maître de la zone, en lui indiquant le fichier de zone à utiliser. Nous n’avons actuellement qu’un seul serveur autoritaire (serveur primaire). Il faut donc désactiver le transfert de zone puisqu’il n’y a pas de serveur secondaire.

```
type master;
allow-transfer {none;};
```

- Pourquoi interdit-on la récursion ? 

Pour augmenter sa sécurité, sinon il pourrait être utiliser comme résolveur public

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

C'est déjà mis en place par ovh.

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

[named.conf](https://github.com/Saint-Patic/Admin2/blob/main/tp4/named.conf)

```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};


zone "l2-1.ephec-ti.be." {
  type master;
  file "/etc/bind/zone/l2-1.zone";
  allow-transfer {none; };
};
```

[l2-1.zone](https://github.com/Saint-Patic/Admin2/blob/main/tp4/l2-1.zone)

```
$ORIGIN l2-1.ephec-ti.be.
$TTL 86400

@       IN      SOA     ns.l2-1.ephec-ti.be.   hostmaster.l2-1.ephec-ti.be. (
                        2025032101 ; serial
                        21600      ; refresh after 6 hours
                        3600       ; retry after 1 hour
                        604800     ; expire after 1 week
                        86400 )    ; minimum TTL of 1 day


l2-1.ephec-ti.be.       IN      NS      ns.l2-1.ephec-ti.be.
ns.l2-1.ephec-ti.be.       IN      A       54.36.182.244

ns      IN      A       54.36.182.244
www     IN      A       54.36.182.244
blog    IN      CNAME   www
```

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
On a utilisé la commande `dig`

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

![image](https://github.com/user-attachments/assets/c44ae02f-b16c-4c38-b12c-b6bb8c1ac243)

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
Les logs ont été configurés pour être accessible via `docker logs dns`

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

[Dockerfile](https://github.com/Saint-Patic/Admin2/blob/main/tp4/Dockerfile)

```
FROM ubuntu/bind9:9.18-22.04_beta

COPY named.conf /etc/bind/named.conf
COPY l2-1.zone /etc/bind/zone/l2-1.zone
RUN chown -R bind:bind /etc/bind/zone && \
    chmod -R 770 /etc/bind/zone
```

- Comment avez-vous validé votre image ? 
Avec les logs et ensuite via l'outil [zonemaster](https://www.zonemaster.net/en/run-test)

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

```
l2-1.ephec-ti.be.       IN      NS      ns.l2-1.ephec-ti.be.
ns.l2-1.ephec-ti.be.       IN      A       54.36.182.244
```

- Montrez via des screenshots que la délégation fonctionne.  
![image](https://github.com/user-attachments/assets/d170374b-84db-453f-b038-7f275a5009c8)


## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
![image](https://github.com/user-attachments/assets/9598c551-274c-4cff-b187-d943d73187f4)

- Expliquez avec vos mots ce que signifie chaque test

* **Delegation** : Vérifie si les serveurs de noms de la zone sont bien fonctionnels.
* **Systeme** : S'assure que les serveurs DNS respectent les bonnes pratiques et ne présentent pas de problèmes techniques.
* **Basic** : Contrôle d'éléments comme les enregistrements DNS.
* **Address** : Vérifie si les adresses IP des serveurs DNS sont correctes et joignables.
* **Connectivity** : Teste si les serveurs DNS sont accessibles depuis différents réseaux, en IPv4 et IPv6.
* **Consistency** : Vérifie si toutes les copies des enregistrements DNS sont identiques sur tous les serveurs.
* **DNSSEC** : Teste si la zone est sécurisée avec DNSSEC.
* **Nameserver** : Vérifie la configuration des serveurs de noms, leur réponse et leur fonctionnement.
* **Syntax** : Vérifie que les enregistrements DNS sont bien écrits et conformes aux normes.
* **Zone**: Analyse la configuration générale de la zone DNS pour détecter d'éventuelles erreurs.

- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées

Il a fallu rajouter ces deux lignes dans notre `named.conf` pour activer DNSSEC: 

```
inline-signing yes;
dnssec-policy default;
```

- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS

Il faut tout d'abord générer une clé dans notre container dns:

```
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE -f KSK <zone>
```

Ensuite, il suffit de générer le RR DS à partir de notre clé:

```
dnssec-dsfromkey -2 <key>.key
```

- Reproduisez ici votre record DS. 

`l2-1.ephec-ti.be. IN DS 18020 8 2 532B859CC65689B4B9EB47F90D64AF17411A343E600FD62EB3ED7762830BD292`

## 2.3. Tester la sécurisation d'une zone DNS

- Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés.

On a utilisé ce [site](https://dnssec-analyzer.verisignlabs.com/l2-1.ephec-ti.be) pour vérifier notre dns. L'erreur correspond au fait que notre RR DS n'est pas présent dans la zone parent.

![image](https://github.com/user-attachments/assets/8b6bf5da-3f9b-4d17-97b9-14a2db95e10a)
 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  




