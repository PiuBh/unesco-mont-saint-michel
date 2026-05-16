# Mont-Saint-Michel — Site web UNESCO

> SAE 1-05/06 · Projet pluridisciplinaire · BUT Informatique 1re année · Université Gustave Eiffel

Site web statique multilingue dédié au Mont-Saint-Michel, patrimoine mondial de l'UNESCO. Projet mené en groupe de 5, couvrant l'intégralité du cycle de conception : recherche, design thinking, maquettage, et développement.

## Présentation

Le projet a suivi une méthodologie professionnelle complète :

1. **Recherche** — collecte et synthèse d'informations sur le Mont-Saint-Michel
2. **Tableau synoptique** — structuration du contenu
3. **Planning Gantt** — répartition des tâches dans le temps
4. **Design Thinking** — identification des besoins utilisateurs via personas et questionnaire
5. **Wireframing** — maquettes basse fidélité
6. **Maquette haute fidélité** — design réaliste avant développement
7. **Développement** — intégration HTML/CSS/JS
8. **Présentation** — support Canva pour la soutenance

## Équipe & rôles

Projet réalisé en groupe de 5 étudiants.

| Rôle | Description |
|---|---|
| **Chef de projet** | Coordination de l'équipe, animation des réunions, répartition des tâches, personas, questionnaire utilisateur, présentation Canva, aide au développement |
| Développement (×2) | Intégration HTML/CSS/JS |
| Design | Wireframing et maquette haute fidélité |
| Contenu | Recherche et rédaction |

## Fonctionnalités

- **Site multilingue** — Français, Anglais, Arabe (avec support RTL)
- **Histoire** — chronologie complète du Mont-Saint-Michel
- **Architecture** — présentation détaillée (abbatiale, cloître, cryptes, réfectoire, remparts, salle des chevaliers)
- **Visite virtuelle** — immersion interactive
- **Parcours** — carte interactive via Leaflet.js
- **Quiz / Jeux** — deux mini-jeux interactifs pour tester ses connaissances
- **Infos pratiques** — horaires, tarifs, accès

## Stack technique

- **HTML5** / **CSS3** — structure et style (thème clair/sombre)
- **JavaScript** — interactions, quiz, navigation
- **Leaflet.js** — carte interactive du parcours
- **Tailwind CSS** — utilisé sur les pages de jeux
- **Google Fonts** — typographies Oswald & Open Sans

## Structure du projet

```
Unesco/
├── index.html                        # Accueil (FR)
├── index-en.html                     # Accueil (EN)
├── index-ar.html                     # Accueil (AR)
├── histoire.html                     # Histoire (FR/EN/AR)
├── architecture.html                 # Architecture — vue générale
├── architecture-abbatiale.html       # Abbatiale (FR/EN/AR)
├── architecture-cloitre.html         # Cloître (FR/EN/AR)
├── architecture-cryptes.html         # Cryptes (FR/EN/AR)
├── architecture-refectoire.html      # Réfectoire (FR/EN/AR)
├── architecture-remparts.html        # Remparts (FR/EN/AR)
├── architecture-salle-chevaliers.html# Salle des chevaliers (FR/EN/AR)
├── visite-virtuelle.html             # Visite virtuelle
├── parcours.html                     # Carte interactive
├── jeux.html                         # Quiz interactif
├── jeux2.html                        # Jeu complémentaire
├── infos-pratiques.html              # Infos pratiques (FR/EN/AR)
└── assets/                           # Images, vidéo, médias
```

## Lancer le projet

Aucune installation requise — ouvrir `index.html` dans un navigateur.
