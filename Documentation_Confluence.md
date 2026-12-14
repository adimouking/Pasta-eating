# I Maestri del Pennello — Documentation du projet

## Présentation et objectif

I Maestri del Pennello est un prototype pédagogique de galerie d’art numérique. Il permet de parcourir des œuvres, de les rechercher et de consulter leurs détails. Il permet aussi d’ajouter une œuvre dans le navigateur local et de préparer un courriel de contact.

**Problématique :** comment proposer une galerie simple à parcourir et facile à enrichir dans le cadre d’un projet étudiant ?

Les trois œuvres initiales et leurs artistes sont fictifs et servent à la démonstration. La galerie est un prototype ; elle n’est pas une plateforme de vente ni un service d’hébergement partagé.

## Équipe

- Skander HARROUSSI : Product Owner.
- Adam ATTIE : Scrum Master.
- Mahmud Khan ARAKANI : développeur.
- Alice LE METAYER : rôle à compléter.
- Contributions individuelles détaillées : à compléter par l’équipe.

Le prototype et cette documentation ont été préparés avec l’assistance d’une intelligence artificielle. L’équipe doit vérifier les résultats et rester capable de les expliquer.

## Utilisateurs et fonctionnalités

Le visiteur peut parcourir la collection, rechercher par titre ou artiste, ouvrir une fiche détaillée et préparer un message à la galerie. La personne qui alimente la galerie peut ajouter un titre, un artiste, une description et une image facultative.

### Critères d’acceptation

1. Le catalogue présente le titre, l’artiste et un visuel pour chaque œuvre.
2. Une recherche filtre les œuvres ; un message s’affiche en l’absence de résultat.
3. La fiche d’une œuvre présente son titre, son artiste, son image et sa description.
4. Les champs obligatoires de l’ajout sont contrôlés. L’œuvre ajoutée apparaît dans le catalogue et reste enregistrée après actualisation dans le même navigateur.
5. Le contact prépare un message dans une application de messagerie, sans l’envoyer automatiquement.

## Guide utilisateur et démonstration

1. Conserver ensemble les fichiers du projet, puis ouvrir `index.html` dans un navigateur moderne.
2. Rechercher un titre ou un nom d’artiste, puis effacer la recherche.
3. Ouvrir une fiche œuvre et la fermer.
4. Ajouter une œuvre, puis actualiser la page pour vérifier sa conservation dans ce navigateur.
5. Utiliser le lien de contact pour ouvrir un brouillon adressé à skander.harroussi@efrei.net. Vérifier le message avant tout envoi.

Pour une solution de secours, conserver une copie du dossier sur une clé USB et préparer des captures d’écran du catalogue, d’une fiche et de l’ajout.

## Documentation technique

Le projet utilise HTML (`index.html`), CSS (`style.css`) et JavaScript (`app.js`). Aucun serveur ni installation n’est nécessaire pour ouvrir le prototype. Les œuvres ajoutées sont enregistrées dans le stockage local du navigateur (`localStorage`).

Les images ajoutées sont limitées à 1 Mo chacune et restent soumises à l’espace disponible dans le navigateur. Les polices distantes disposent de solutions de repli locales.

### Parcours fonctionnels

```mermaid
flowchart LR
  V[Visiteur] --> C[Consulter le catalogue]
  V --> R[Rechercher]
  C --> F[Ouvrir une fiche]
  F --> M[Préparer un courriel]
  G[Gestionnaire] --> A[Ajouter une œuvre]
  A --> L[Stockage local du navigateur]
  L --> C
```

Ce diagramme décrit les parcours ; il ne remplace pas un diagramme UML formel si celui-ci est exigé.

## Limites et sécurité des données

- Les ajouts ne sont pas partagés entre les membres : ils restent dans le navigateur et sur l’appareil utilisés. Effacer les données du navigateur peut les supprimer.
- Il n’y a pas de serveur, de base de données partagée, de compte utilisateur ni de paiement.
- Le contact dépend d’une application de messagerie configurée. L’envoi effectif est une action de l’utilisateur.
- Les œuvres et noms d’artistes initiaux sont fictifs.

## Gestion agile et état

Le backlog Jira comprend un epic « Découverte et catalogue des œuvres » et des tickets couvrant le catalogue, les fiches, la recherche, l’ajout, le contact, les profils d’artistes et la documentation. Les priorités et estimations figurant dans certaines descriptions sont proposées et doivent être validées par l’équipe.

Le Sprint 1 était vide lors de la dernière vérification. La planification du sprint, les liens entre tickets et epic, ainsi que l’état réel des tickets restent à vérifier. Ne pas présenter de vélocité ou de burndown comme un historique réel sans données correspondantes.

Les tests rapportés par Skander portent sur l’ouverture du brouillon de contact et la persistance après actualisation d’œuvres avec descriptions et images. L’envoi effectif du mail n’a pas été testé. La recherche et les fiches doivent être vérifiées avant présentation si ce n’est déjà fait.

## Liens

- Jira : https://the-absolute-of-art.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog
- GitHub : à compléter après création et vérification du dépôt.
- Confluence : à compléter après publication de cette documentation.
- Campus EFREI Paris-Villejuif : 30-32 avenue de la République, 94800 Villejuif.
