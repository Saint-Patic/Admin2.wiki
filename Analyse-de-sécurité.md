# 1 - Identifier les biens à protéger

## Schéma réseau

![image](https://github.com/user-attachments/assets/d08509a8-66b4-4db8-94de-f00d5906782d)

Légende : Ce qui ressemble à une gaufre pas très appétissante est censé être le pare-feu 

# 2 - Lister les vulnérabilités et menaces pesant sur ces biens

- La DB
- les configs du serveur mail
- les configs du serveur dns
- les confifs du dmz
- les configs du nginx


# 3 - Evaluer les risques

- vols des données de la db
- toutes les confis sur un seul vps : faille d'un des containers qui compromettrai le vps 
- risques du serveur mail : utilisé comme relai pour envoyer des spams
- risque de se faire DDoS le dns si mal protégé



# 4 - Choisir et mettre en oeuvre des contre-mesures pour contrer les risques

- Filtrage du réseau : utilisation d'un pare-feu
- isolation des containers : ne pas utiliser un seul container qui contiendrai toutes les configurations mais un par serveur
- Utilisation de Fail2Ban pour éviter que des bots accèdent au vps
- créer une clé ssh qui n'est utilisé que pour accéder au vps 

 
# 5 - Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)
# 6 - Evaluer et maintenir les contre-mesures