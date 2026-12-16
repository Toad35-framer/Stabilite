# Simul’ Stabilité — Beta v1.0

Simulateur pédagogique de contreventement : un bâtiment à ossature en 3D qu’on pousse à la souris, qu’on contrevente, puis qu’on soumet au vent et au séisme pour le voir tenir… ou s’effondrer comme un château de cartes.

**Utiliser l’outil :** [https://toad35-framer.github.io/outils-bois/simul-stabilite/](https://toad35-framer.github.io/Stabilite/)

## Deux modes au démarrage

- **Missions** : 3 initiations (le triangle, le câble, la diagonale bois et le panneau) puis 15 missions en trois blocs (stabilité de base, vent, séisme). Chaque mission part d’un bâtiment qui ne tient pas, avec ses contraintes, ses outils débloqués, 3 indices au maximum et une épreuve automatique. Chaque réussite débloque la suivante.
- **Libre** : tous les outils et tous les réglages, pour construire et tester ce qu’on veut.

## Ce que fait l’outil

1. **Bâtiment** : RDC à R+2, 1 à 10 travées, simple ou double pente, files repérées (1, 2… / A, B…), plan en L ou en U, poteaux retirés (porte-à-faux), couverture tuiles, ardoises ou bac acier.
2. **Contreventement** : câbles acier (traction seule), diagonales bois (flambement), liens de sablière et de faîtage, panneaux, murs en parpaing ou en béton banché, ouvertures.
3. **Assemblages et ancrages** : articulés, semi-rigides ou rigides ; pieds articulés ou encastrés ; murs posés, équerres, équerres renforcées ou ancrages d’about ; charpente pointée, sur équerres ou feuillards.
4. **Sollicitations** : poussée à la souris, vent (rose des vents, rafales, pression intérieure avec les ouvertures, vent avancé selon l’Eurocode 1-4 avec ses zones), séisme par zone (signal irrégulier, sinus, balayage de fréquence pour la résonance).
5. **Lecture** : efforts en couleur (bleu traction, rouge compression), animation réaliste de la destruction, centre de gravité G et centre de torsion C, diagnostic de stabilité, mesures en direct, lexique.

Tout tourne dans le navigateur, sans compte ni serveur. Les saisies et la progression des missions sont gardées sur l’appareil.

## Avertissement

Outil pédagogique : la simulation donne des ordres de grandeur pour comprendre le contreventement. Elle ne remplace ni une note de calcul (Eurocodes 1, 5 et 8) ni l’avis d’un bureau d’études.

## Auteurs et licence

J. Pineau, avec Claude.
Licence Creative Commons BY-NC-ND 4.0 : https://creativecommons.org/licenses/by-nc-nd/4.0/deed.fr
