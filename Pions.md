# Pions

N'importe quel mob devient un pion de jeu d'un coup de Baguette de jetons ; on le range et le pose avec un Jeton.

<img src="media/pions-sur-les-cases.jpg" width="660">

## Baguette de jetons (Tokenizer Wand)

<img src="media/pions-sort-baguette.jpg" width="480" alt="Le sort de pion sur une vache">

- **Obtenir** (non empilable) :

  | |
  |---|
  | [Boule de cristal en grenat](Objets-divers) |
  | bloc d'or |
  | bâton de Blaze |
- **Utiliser** : clic droit sur un mob → le **sort de pion** s'ouvre en bas de l'écran, sans mettre le jeu en pause.
  - Curseur de taille : **0,25 à 2,00 blocs**, pas de 0,05, défaut 1,00. C'est la plus grande dimension du mob (hauteur, ou largeur s'il est plus large). Aperçu en direct sur le mob + anneau de particules à la future hauteur.
  - Molette ou flèches : ajuster · Entrée : lancer · Échap : annuler.
  - Le sort se ferme si vous vous éloignez à plus de 10 blocs ou lâchez la baguette.
- **Résultat** : le mob perd son IA, devient invulnérable, garde son nom affiché ; vous en êtes le propriétaire. Animation d'écrasement + Lévitation II pendant 6,5 s. Recharge de la baguette : 0,5 s.
- **Redimensionner** : même clic droit sur un de vos pions → « Sort de redimensionnement » (couleur conservée).
- Impossible sur le Dragon de l'Ender et le Wither.
- **Astuces** : il n'y a pas de sort inverse : un pion reste un pion.

## Nom, couleur et socle

- **Nom** : le nom personnalisé du mob s'il en a un, sinon votre pseudo.
- **Couleur** : calculée d'après la **texture du mob** (sa couleur dominante ; à égalité, tirage au hasard) ; à défaut, la couleur principale de son œuf d'apparition. Le nom prend cette couleur.
- **Socle** : chaque pion repose sur un socle octogonal de 3 px, teinté de la couleur du nom (gris clair si le nom n'est pas coloré). Son rayon suit la largeur du pion.
- **Utiliser** : clic droit avec une teinture sur le pion → recolore le nom, donc le socle (et la case de départ s'il y est lié).

## Jeton (Token)

- **Obtenir** (non empilable) — recette telle qu'écrite dans le fichier :

  | | | |
  |---|---|---|
  | [Granulés de plastique](Plastique) | | |
  | Granulés de plastique | | |
  | Granulés de plastique | boîte de Shulker | Granulés de plastique |
- **Utiliser** :
  - Jeton vide, clic droit sur un pion : il est rangé dedans (le Jeton s'appelle « Token of … »). Seulement **votre** pion (ou en créatif / opérateur).
  - Jeton plein, clic droit sur un bloc : le pion réapparaît dessus, taille, propriétaire et couleur conservés.
- **Astuces** : c'est **la** façon de déplacer un pion à la main (la baguette ne déplace plus). Posez-le sur une [[case de départ|Plateau-et-cases]] pour l'inscrire à la partie.

## Déplacer un pion

- **Utiliser** : lancez un [[dé|Des]] près du pion. Le dé fait avancer un pion à **25 blocs** au plus, sans pas en cours :
  - hors partie : vos pions ou les pions sans propriétaire ;
  - en partie : seulement le pion dont c'est le tour.
  - S'il y en a plusieurs, le plus proche du dé. Départ 1,5 s après le lancer.
- Taper un pion :
  - au repos, hors partie : rappel « Pour me déplacer, stocke-moi dans un Token » ;
  - en mouvement : affiche les pas restants et relance un déplacement bloqué.
- Un pion ne subit aucun dégât (seuls `/kill`, le vide… l'éliminent).
- Parcours, bifurcations, pauses : [[Plateau et cases|Plateau-et-cases]].

## Enchantement Maître du jeu (Game Master)

- **Obtenir** : enchantement **trésor**, niveau I, uniquement sur la Baguette de jetons (enclume + livre). Jamais à la table d'enchantement ni chez les bibliothécaires.

  | Source | Chance |
  |---|---|
  | coffre de manoir | 25 % |
  | évocateur tué par un joueur | 5 % |
  | illusionniste tué par un joueur | 25 % |
- **Utiliser** (baguette en main) :
  - redimensionner le pion de n'importe quel joueur ;
  - `/steveparty exclude` sur n'importe quel pion, même sans participer à la partie (voir [[Déroulement d'une partie|Deroulement-d-une-partie]]).
- **Astuces** : les opérateurs (niveau 2) ont déjà ces droits sans la baguette.
