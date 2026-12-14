# I Maestri del Pennello — prototype de galerie

Prototype pédagogique simple : catalogue, recherche, fiche d’œuvre, ajout local et préparation d’un message de contact. Ouvrir `index.html` dans un navigateur moderne ; aucune installation ni connexion serveur n’est nécessaire. Les trois œuvres et noms d’artistes initiaux sont fictifs.

## Démonstration

1. Ouvrir la galerie et rechercher « Camille », puis effacer la recherche.
2. Ouvrir une fiche œuvre et la fermer.
3. Ajouter une œuvre avec un titre, un artiste et une description ; elle apparaît dans le catalogue et reste enregistrée après actualisation dans le même navigateur.
4. Le lien de contact ouvre l’application de messagerie configurée avec l’adresse scolaire `skander.harroussi@efrei.net`. L’utilisateur vérifie et envoie lui-même le message.

## Limites

Les ajouts sont stockés uniquement dans le navigateur utilisé, pas partagés entre utilisateurs. Effacer les données du navigateur les supprime. Les images ajoutées sont limitées à 1 Mo et soumises à l’espace disponible. Le contact ne transmet rien automatiquement : il prépare un courriel que l’utilisateur doit envoyer. Aucun compte, paiement, serveur ou base de données n’est implémenté. Les polices distantes sont facultatives ; des polices locales prennent le relais hors ligne.

## Équipe et liens à compléter

- Skander HARROUSSI — Product Owner : définit les besoins, les priorités et les tâches du produit.
- Adam ATTIE — Scrum Master : facilite l’organisation, clarifie les demandes et aide à lever les obstacles.
- Mahmud Khan ARAKANI et Alice LE METAYER — développeurs : travaillent sur le site, ses fonctionnalités et leur vérification.
- Campus EFREI Paris-Villejuif : 30-32 avenue de la République, 94800 Villejuif.
- Jira : https://the-absolute-of-art.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog
- Dépôt GitHub : https://github.com/adimouking/Pasta-eating
- Documentation Confluence : https://the-absolute-of-art.atlassian.net/wiki/x/AoA4AQ

## Organisation proposée

Objectif produit : permettre de découvrir une galerie et de consulter ses œuvres. Sprint proposé : rendre démontrable le parcours catalogue → fiche → ajout local. Une story est terminée lorsque ses critères sont vérifiés, que la navigation fonctionne et que ses limites sont documentées. Les estimations Jira sont des propositions à discuter, non des mesures historiques.

## Structure

`index.html` contient les sections et formulaires, `style.css` la présentation et `app.js` les données et interactions. Diagramme fonctionnel : visiteur → catalogue → fiche → courriel ; gestionnaire → formulaire → stockage local → catalogue. Aucun historique de sprint, revue, contribution ou test d’équipe n’est présumé : à compléter selon la réalité du projet.
