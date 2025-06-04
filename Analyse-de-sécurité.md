Auteurs: Mr. Alexis Demarcq, Mr. Quentin Henrard et Mr. Nathan Lemaire

# 1 - Identifier les biens à protéger

## Schéma réseau

![image](https://github.com/user-attachments/assets/28498abb-e1ed-4cca-9959-fcb1ae866cca)

Voici une représentation de notre réseau VPS, il comprend un pare-feu, ici iptables, pour sécurisé les ports ouverts, comme 80 et 443 pour HTTP et HTTPS, sur notre VPS mais nous disposons aussi de fail2ban qui permet d'exclure des IPs suspectes qui essaieraient d'attaquer notre VPS. Il y a 3 grandes parties dans notre réseau :
* WWW: composé lui même d'un docker nginx, un autre PHP et enfin d'une base de données MariaDB. La db et PHP sont isolés grâce à un réseau DMZ et communique entre-eux par une connexion DB_NET. Notre service WWW utilise les ports 80 pour HTTP et 443 pour HTTPS.
* DNS: permet de lancer notre DNS pour résoudre notre sous-domaine, le port utilisé est le 53.
* Mail:gère notre réseau mail via les ports 25, 143, 465, 587 et 993.

# 2 - Lister les vulnérabilités et menaces pesant sur ces biens

### a) Config faites maison
* Erreurs de configuration ce qui peut entraîner plusieurs problèmes différents comme le DNS qui ne fonctionne pas correctement
* Aucune garantie que le système va tenir sur le long terme car non testé
* Protection moins fiable contre des attaques DoS ou autre

### b) Services sur un même VPS
* Si une panne se présente, tous les services tombent en même temps
* Conflits de ports
* Surcharge du VPS à cause de toutes les configs qui peut amener à des ralentissements
* Si attaque réussit, accès à tous les services

### c) Chiffrement TLS/SSL et certificats
* Si manquant, données et mots de passe exposés(MITM)
* Oublie potentiel du renouvellement des certificats
* Certificats mal générés: mauvais nom de domaine

### d) Maintenance
* Si oublie de mise à jour, les protocoles de sécurité et les services seront obsolètes
* En cas d'incident, il y aura une perte des données si aucune sauvegarde n'est prévue

### e) Serveur mail non sécurisé
* Pourrait être utilisé comme relais pour distribuer des spams (open relay)
* Données contenues dans les mails pourront être volées
* Interception des mails si aucun certificat mis en place
* Risques de spoofing et de pishing si absence de SPF ou DKIM ou DMARC


# 3 - Evaluer les risques

| N° | Menace / Vulnérabilité                                                                 | Impact  | Probabilité | Niveau de risque | Mesures de sécurité                                      |
|----|------------------------------------------------------------------------------------------|---------|--------------|------------------|----------------------------------------------------------|
| a  | Erreurs de config, DNS mal configuré, faible protection DoS, stabilité non garantie     | Élevé   | Moyenne      | Élevé            | Revue régulière des configs, tests, durcissement         |
| b  | Panne globale, conflits de ports, surcharge VPS, surface d'attaque plus large           | Élevé   | Élevée       | Élevé         | Isolation par conteneurs, supervision, firewall   |
| c  | Données exposées (MITM), oublis de renouvellement, certificat mal généré                | Élevé   | Moyenne      | Élevé            | Surveillance auto, renouvellement via Certbot  |
| d  | Obsolescence logicielle, perte de données                                                | Élevé   | Moyenne      | Élevé            | Mises à jour régulières, backup planifié et vérifié      |
| e  | Relais de spam (open relay), vol/interception de mails, spoofing                        | Élevé   | Élevée       | Élevé         | Configuration stricte, TLS, SPF, DKIM, DMARC             |



# 4 - Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
Différentes contre-mesures ont été appliquées pour obtenir une bonne sécurisation de notre VPS.

### Accès au VPS
* Accès au VPS uniquement possible via une clé ssh unique à chaque membres du groupe et sans mot de passe pour une meilleure sécurisation de l'accès au VPS
* Port par défaut de connexion modifié

### Pare-feu et service de bannissement
* Ajout d'un pare-feu pour sécurisé le VPS contre les attaques
* Ajout de fail2ban pour bannir les IPs qui tentent d'accéder au VPS sur plusieurs tentatives ratées

### Droits restreints
Les utilisateurs que nous utilisons pour les TPs disposent des droits les plus bas possibles, comme ça même si quelqu'un arrive à s'y connecter, il sera restreint dans ces "mouvements".

### Maintenance du VPS et des certificats
* Mises à jour régulières des logiciels et des différents services
* Renouvellement automatiques des certificats avec certbot pour ne jamais en manquer
* Consultations régulières des logs pour vérifier l'activité sur le VPS et vérifier que tout est en ordre


# 5 - Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)
Même après la mise en place de mesures de sécurité, des risques résiduels subsistent. Il faut donc organiser une réaction en cas d'incident dans notre infrastructure.

### Détection
* Surveillance des logs des différents services pour détecter des comportements anormaux
* Outils d’analyse de sécurité comme fail2ban pour alerter en cas d’accès suspects ou de tentatives d’intrusion
* Monitoring réseau via netstat ou nmap pour détecter les ouvertures de ports non autorisées

### Réaction
* Procédure d’arrêt rapide de certains services si un comportement malveillant est détecté
* Communication interne claire : qui est responsable, quoi faire selon le type d’incident
* Blocage immédiat d’IP malveillantes avec iptables et fail2ban

### Récupération
* Sauvegardes régulières et vérifiées des bases de données et des fichiers critiques.
* Reconstruction rapide de services à partir d’images Docker saines.
* Documentation des incidents pour améliorer la prévention future (retour d’expérience).

## Organisation de la réponse en cas d’incident
* Détection de l’incident
* Réaction à l’incident
* Récupération après incident

En ce qui concerne le RPO (Recovery Point Objective) et le RTO (Recovery Time Objective):

- **RPO (Recovery Point Objective)** :  
  Fixé à 1 heure, ce qui signifie qu’en cas de panne, nous acceptons au maximum la perte d’une heure de données.  
  → Cela nécessite des sauvegardes fréquentes et automatisées (ex. : toutes les 30 à 60 minutes) vers un stockage externe.

- **RTO (Recovery Time Objective)** :  
  Fixé à 2 heures, c’est le délai maximal d’indisponibilité acceptable pour un service critique (site web, serveur mail).  
  → Cela implique :
  - Des scripts de redéploiement rapide (Docker Compose)
  - Des images validées et maintenues à jour
  - Une équipe capable d’intervenir sans délai

# 6 - Evaluer et maintenir les contre-mesures
Pour s'assurer et maintenir nos contre-mesures, nous devons les revoir le plus souvent possible pour les mettre à jours par rapport au potentielles failles ou attaques observés par exemple dans les logs. Il faut absolument aussi maintenir le VPS à jour le plus souvent possible pour garantir une stabilité maximale.

## Évaluation régulière de l’efficacité

- Tests réguliers de sécurité
- Analyse des logs
- Suivi des indicateurs de sécurité
- Audit de configuration

## Mise à jour et maintenance continue

- Mises à jour régulières
- Revue des configurations de sécurité
- Rotation des logs et sauvegardes
- Formation continue
