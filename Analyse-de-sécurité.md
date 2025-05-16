Auteurs: Mr. Alexis Demarcq, Mr. Quentin Henrard et Mr. Nathan Lemaire

# 1 - Identifier les biens à protéger

## Schéma réseau

![image](https://github.com/user-attachments/assets/28498abb-e1ed-4cca-9959-fcb1ae866cca)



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

- Filtrage du réseau : utilisation d'un pare-feu
- Isolation des containers : ne pas utiliser un seul container qui contiendrai toutes les configurations mais un par serveur
- Utilisation de Fail2Ban pour éviter que des bots accèdent au vps
- Créer une clé ssh qui n'est utilisé que pour accéder au vps 
- Durcir les règles des services pour une meilleur protection
 
# 5 - Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

## Risques résiduels possibles

Parmi les principaux risques qui peuvent persister malgré les protections mises en place, on peut identifier :

- Les failles inconnues
- Des attaques par force brute
- Des erreurs de configuration
- Des fuites de données

## Organisation de la réponse en cas d’incident

- Détection de l’incident
- Réaction à l’incident
- Récupération après incident

# 6 - Evaluer et maintenir les contre-mesures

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