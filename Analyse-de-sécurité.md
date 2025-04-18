**Petite mention: il y a des choses à laquelle on ne savait pas quoi trop répondre car notre VPS est mort ce vendredi. Pour une raison qui nous échappe, il a crash dans la nuit. Dubruille nous a aidé mais sans succès, du coup on a dû le reset mais on a tjrs pas eu le temps de le reconfiguré.**

# 1 - Identifier les biens à protéger

## Schéma réseau

![image](https://github.com/user-attachments/assets/d08509a8-66b4-4db8-94de-f00d5906782d)

Légende : Ce qui ressemble à une gaufre pas très appétissante est censé être le pare-feu 

# 2 - Lister les vulnérabilités et menaces pesant sur ces biens

- La DB
- Les configs du serveur mail
- Les configs du serveur dns
- Les confifs du dmz
- Les configs du nginx


# 3 - Evaluer les risques

- Vols des données de la db
- Toutes les confis sur un seul vps : faille d'un des containers qui compromettrai le vps 
- Risques du serveur mail : utilisé comme relai pour envoyer des spams
- Risque de se faire DDoS le dns si mal protégé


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