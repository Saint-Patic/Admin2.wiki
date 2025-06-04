Auteurs: Mr. Alexis Demarcq, Mr. Quentin Henrard et Mr. Nathan Lemaire

# 1 - Identifier les biens à protéger
### Liste des biens

_**Biens physiques**_
* VPS (Virtual Private Servers) : Nos trois VPS OVH hébergent nos conteneurs Docker. Ils constituent la base matérielle de notre déploiement. Leur compromission aurait un impact direct sur l’ensemble des services.

_**Biens logiques**_
* Certificats TLS/SSL : Émis par Let’s Encrypt pour notre domaine *.l2-1.ephec-ti.be, ils assurent la confidentialité des communications web.

* Fichiers de configuration : Concernent les services DNS, Web et Mail. Ils contiennent souvent des informations sensibles (routes, identifiants, clés…).

_**Ressources logicielles :**_

* Images Docker

* Volumes de données persistants

* Scripts de déploiement (docker compose)

* Fichiers .env

_**Biens immatériels**_
* Disponibilité des services (www, dns, mail)

* Confidentialité des données utilisateurs et système

* Intégrité des informations transmises et stockées

* Fiabilité et réputation de l’infrastructure

## Schéma réseau

![image](https://github.com/user-attachments/assets/28498abb-e1ed-4cca-9959-fcb1ae866cca)

Voici une représentation de notre réseau VPS, il comprend un pare-feu, ici iptables, pour sécurisé les ports ouverts, comme 80 et 443 pour HTTP et HTTPS, sur notre VPS mais nous disposons aussi de fail2ban qui permet d'exclure des IPs suspectes qui essaieraient d'attaquer notre VPS. Il y a 3 grandes parties dans notre réseau :
* WWW: composé lui même d'un docker nginx, un autre PHP et enfin d'une base de données MariaDB. La db et PHP sont isolés grâce à un réseau DMZ et communique entre-eux par une connexion DB_NET. Notre service WWW utilise les ports 80 pour HTTP et 443 pour HTTPS.
* DNS: permet de lancer notre DNS pour résoudre notre sous-domaine, le port utilisé est le 53.
* Mail:gère notre réseau mail via les ports 25, 143, 465, 587 et 993.

# 2 - Lister les vulnérabilités et menaces pesant sur ces biens

| Bien | Confidentialité  | Intégrité | Disponibilité |
|-----------------------------|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| VPS OVH | Clés SSH mal protégées | Configurations système modifiables | Dépendance OVH, absence de redondance |
| Certificats TLS | Accès non restreint aux fichiers de certificats | Mauvaise gestion des certificats                                                | Expiration non surveillée |
| Fichiers de configuration | Secrets en clair (mots de passe, tokens) | Risque de modification ou suppression | Impact en cas de suppression |
| Volumes Docker | Données non chiffrées | Altération ou suppression | Perte ou corruption des données |
| Images Docker | Utilisation d’images non officielles | Images compromises ou modifiées | Incompatibilités ou crash à l'exécution |
| Service DNS | Fuite de zones DNS | Redirections malveillantes (DNS spoofing) | Serveur DNS injoignable |
| Service www | Accès non sécurisé aux interfaces (fichiers sensibles, admin) | Risque d’injection, mauvaise configuration | DDoS, surcharge réseau, erreurs applicatives |
| Service mail | Clés DKIM et TLS accessibles | Modification des entêtes, spams, usurpation d'identité                          | Retard de livraison, perte de mails, refus de relais |
| Données utilisateur | Données non chiffrées | Mauvaise validation des entrées utilisateur | Base de données indisponible ou mal gérée |

# 3 - Evaluer les risques

| #  | Menace | Probabilité | Impact   | Estimation du risque |
|----|------------------------------------------------------------------------------|-------------|----------|----------------------|
| 1  | Clés SSH exposées sur le VPS | Moyenne | Fort | Élevé |
| 2  | Fuite de certificats TLS (via mauvaise config ou accès disque) | Faible | Moyen | Moyen |
| 3  | Suppression ou altération des fichiers de configuration | Moyenne | Fort | Élevé |
| 4  | Fuite de données par fichiers de logs | Moyenne | Moyen | Moyen |
| 5  | Compromission du service DNS (DNS spoofing) | Moyenne | Fort | Élevé |
| 6  | Attaque sur le service Web (XSS, CSRF, etc.) | Moyenne | Fort | Élevé |
| 7  | Fuite ou modification d’e-mails (DKIM/TLS, spoofing) | Moyenne | Fort | Élevé |
| 8  | Perte ou vol de données dans les volumes Docker | Moyenne | Fort | Élevé |
| 9  | Utilisation d’images Docker non sécurisées | Moyenne | Moyen | Moyen |
| 10 | DDoS ou surcharge de trafic sur les services web | Moyenne | Fort | Élevé |

# 4 - Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
Pour limiter les risques identifiés sur notre infrastructure, plusieurs contre-mesures sont mises en place, réparties entre les aspects techniques, organisationnels et opérationnels :

## 1. Clés SSH (VPS)
- Clés fortes utilisées
- Permissions restreintes sur les fichiers (`~/.ssh`)
- Audit régulier des accès
- Documentation des utilisateurs autorisés

## 2. Certificats TLS/SSL
- Renouvellement automatique avec Let's Encrypt (`certbot`)
- Stockage sécurisé
- Monitoring des expirations
- Documentation claire des procédures

## 3. Fichiers de configuration sensibles
- Versionnement dans un dépôt privé
- Accès restreint (permissions Unix + Git)
- Sauvegardes régulières
- Documentation technique à jour

## 4. Fichiers de logs
- Rotation automatique avec `logrotate`
- Durée de conservation limitée
- Anonymisation des logs si nécessaire

## 5. Service DNS
- Accès restreint à l’administration des zones
- DNSSEC activé pour protéger l’intégrité des enregistrements
- Contrôles réguliers via outils comme `dnsviz`

## 6. Service Web
- En-têtes HTTP de sécurité activés (CSP, X-Frame-Options, etc.)
- Validation des entrées utilisateur (anti-injection)
- Mises à jour fréquentes des logiciels (framework, serveur)
- Scans de vulnérabilités OWASP (ex. : avec `nikto`, `zap`)

## 7. Service Mail
- SPF, DKIM et DMARC configurés et testés
- TLS actif pour le chiffrement des échanges
- Monitoring de réputation et d’intégrité via MXToolbox

## 8. Sauvegardes
- Volumes persistants sauvegardés automatiquement
- Stockage externe sécurisé (VPS ou cloud chiffré)
- Tests réguliers de restauration

## 9. Images Docker
- Utilisation d’images officielles ou maintenues
- Scans réguliers avec `trivy`
- Mises à jour planifiées
- Documentation minimale pour le redéploiement

## 10. Protection contre la surcharge
- Limitation de requêtes par IP (rate limiting via Nginx)
- Système de cache activé pour les ressources statiques
- Monitoring du trafic avec alertes en cas de pic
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
