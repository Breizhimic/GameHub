# GameHub

Vitrine de dix jeux web écrits en HTML, CSS et JavaScript, sans framework ni
dépendance. Chaque jeu a son propre dépôt et se joue dans le navigateur ;
GameHub les rassemble sur une page, avec filtres, recherche et statistiques.

**[Ouvrir GameHub](https://breizhimic.github.io/GameHub/)**

![GameHub : la grille des jeux, filtres par catégorie et recherche](docs/apercu.png)

## Les jeux

| Jeu | Genre | Jouer | Code |
| --- | --- | --- | --- |
| Démineur | logique | [jouer](https://breizhimic.github.io/Demineur/) | [Demineur](https://github.com/Breizhimic/Demineur) |
| Snake | action | [jouer](https://breizhimic.github.io/Snake/) | [Snake](https://github.com/Breizhimic/Snake) |
| Tic Tac Toe | logique, contre une IA Minimax | [jouer](https://breizhimic.github.io/TicTacToe/) | [TicTacToe](https://github.com/Breizhimic/TicTacToe) |
| Block Breaker | action | [jouer](https://breizhimic.github.io/BlockBreaker/) | [BlockBreaker](https://github.com/Breizhimic/BlockBreaker) |
| Pong | action, seul ou à deux | [jouer](https://breizhimic.github.io/Pong/) | [Pong](https://github.com/Breizhimic/Pong) |
| Jeu de la Vie | simulation (automate cellulaire) | [jouer](https://breizhimic.github.io/JeuDeLaVie/) | [JeuDeLaVie](https://github.com/Breizhimic/JeuDeLaVie) |
| Centipède | action | [jouer](https://breizhimic.github.io/Centipede/) | [Centipede](https://github.com/Breizhimic/Centipede) |
| Space Invaders | action | [jouer](https://breizhimic.github.io/SpaceInvaders/) | [SpaceInvaders](https://github.com/Breizhimic/SpaceInvaders) |
| Tetris | logique | [jouer](https://breizhimic.github.io/Tetris/) | [Tetris](https://github.com/Breizhimic/Tetris) |
| Barrel Tower | action | [jouer](https://breizhimic.github.io/DonkeyKong/) | [DonkeyKong](https://github.com/Breizhimic/DonkeyKong) |

## Le site

- Les cartes sont générées depuis un seul fichier, `js/data.js` : ajouter un
  jeu revient à y ajouter une entrée.
- Filtres par catégorie, recherche, tri et fiche détaillée pour chaque jeu.
- Statistiques de visites et de parties gardées dans le navigateur
  (`localStorage`), sans outil de mesure d'audience.
- Thème clair ou sombre, menu mobile, raccourcis clavier (`?` pour les afficher).
- Formulaire de contact envoyé par Formspree.

## Structure

```
index.html
css/   style.css, themes.css, animations.css, responsive.css
js/    data.js (les jeux), main.js (cartes, fiches, contact), filter.js,
       stats.js, theme.js, animations.js
```

## Lancer en local

Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```powershell
py -m http.server 8000
```

puis http://localhost:8000.
