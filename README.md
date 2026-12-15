# I Maestri del Pennello - Projet de site de galerie 

Prototype de site html simple : catalogue, recherche, description des œuvres, ajout local d'un oeuvre/artiste et possibilité de conctacter le gérant du site. 
Pour cela : il suffit d'ouvrir "index.html" dans un navigateur (aucune installation nécessaire). 

## Organisation 

**Objectif produit :** permettre de découvrir une galerie et de consulter ses œuvres. 
Sprint proposé : rendre démontrable le parcours catalogue -> fiche -> ajout local. 

## Structure

- "index.html" : contient les sections et formulaires 
- "style.css" : la présentation 
- "app.js" : données et interactions 

## Équipe et liens 

- Membres : Adam ATTIE, Skander HARROUSSI, Mahmud Khan ARAKANI et Alice LE METAYER.
- Product Owner : Skander HARROUSSI 
- Scrum Master : Adam ATTIE  
- Développeurs: Mahmud Khan ARAKANI, Alice LE METAYER 
- Campus EFREI Paris-Villejuif : 30-32 avenue de la République, 94800 Villejuif 
- Jira : https://the-absolute-of-art.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog
- Dépôt GitHub : https://github.com/adimouking/Pasta-eating
- Documentation Confluence : https://the-absolute-of-art.atlassian.net/wiki/x/AoA4AQ

## Démonstration

1. Ouvrir la galerie et rechercher le nom d'un artiste. 
2. Ouvrir une fiche œuvre et la fermer. 
3. Ajouter une œuvre avec un titre, un artiste et une description ; elle apparaît dans le catalogue et reste enregistrée après actualisation dans le même navigateur.
4. Le lien de contact ouvre l’application de messagerie configurée avec l’adresse scolaire "skander.harroussi@efrei.net". L’utilisateur vérifie et envoie lui-même le message.

## Limites

/!\ Effacer les données du navigateur les supprime. 
Les images ajoutées sont limitées à 1 Mo.  
Il n'y a pas de compte ou base de données implémenté. 

Diagramme fonctionnel : visiteur -> catalogue -> fiche -> courriel ; gestionnaire -> formulaire -> stockage local -> catalogue. 

## PlantUML

**CAS D'UTILISATION :**  
<img width="739" height="817" alt="image" src="https://github.com/user-attachments/assets/ea704c24-d472-4288-bfdb-c9a05341e650" />

**CLASSES :** 
<img width="696" height="820" alt="image" src="https://github.com/user-attachments/assets/0ab04074-a63b-482e-a062-1a08ed6fb89c" />

**SEQUENCE D'AJOUT :**  
<img width="1076" height="852" alt="image" src="https://github.com/user-attachments/assets/56c86890-1ba8-4b16-9b44-adc1213bc03f" />
