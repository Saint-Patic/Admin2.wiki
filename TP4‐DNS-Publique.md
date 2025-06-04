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

On a notre dossier `admin2` qui contient tout nos dossiers et fichiers. En ce qui concerne notre dns, on a pas encore faire de dossier spécifique. Donc, tout nos fichiers ce trouve directement dans `admin2`. Ce n'est pas le meilleur mais on le changera à l'avenir. Nous avons aussi un dossier `www` qui contient tout les fichiers nécessaires au bon fonctionnementde notre site statique.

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

  inline-signing yes;
  dnssec-policy default;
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


@       IN      NS      ns.l2-1.ephec-ti.be.
@       IN      A       54.36.182.244

ns      IN      A       54.36.182.244
www     IN      A       54.36.182.244
```

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
- Comment avez-vous validé votre image ? 
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




