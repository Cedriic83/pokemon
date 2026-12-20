# Notre Pokédex

Pokédex partagé pour suivre une collection de cartes Pokémon à deux : les 1025 Pokémon de la Nationale, une carte par Pokémon.
App web installable (Android : Chrome > « Ajouter à l'écran d'accueil »), hébergée sur GitHub Pages, données dans Firebase (Firestore + connexion Google).

## Fichiers

- `index.html` : toute l'app (noms FR/EN inclus).
- `img/s0.webp` … `img/s10.webp` : images officielles, 100 par planche (10 × 10 cases de 128 px).
- `pokedex.json` : la liste `[numéro, nom FR, nom EN, génération]`.
- `firebase-config.js` : configuration Firebase du projet.
- `firestore.rules` : règles de sécurité à coller dans la console Firebase.
- `manifest.json`, `sw.js`, `icon-*.png` : installation sur l'écran d'accueil et cache hors ligne.

## Données (Firestore)

- `own_a/{numéro}`, `own_b/{numéro}` : la carte est possédée par le premier / second collectionneur.
- `dup_a/{numéro}`, `dup_b/{numéro}` : il a un double à donner.
- `config/names` : `{a, b}`, les prénoms affichés.

Sources : noms et images de [PokeAPI](https://github.com/PokeAPI).
