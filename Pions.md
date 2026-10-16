# Pions

N'importe quelle créature devient un pion de jeu d'un coup de Baguette de pions ; on le range et le pose avec un Réceptacle de Pion (l'objet).

<img src="media/pions-sur-les-cases.jpg" width="660">

## Baguette de pions (Tokenizer Wand)

- **Obtenir** (non empilable) :

  | | | |
  |---|---|---|
  | | | [Boule de cristal en lapis](Objets-divers#boule-de-cristal-en-lapis) |
  | | lingot d'or | |
  | lingot d'or | | |
- **Apparence** : baguette dorée à orbe de lapis (manche, collerette, pavillon et joyau bleu lapis, vitreux et lumineux). En main, un carré, deux ronds et un triangle de couleur tournent autour du joyau, en dégradé jusqu'au lapis du joyau.
- **Couleurs du sort** : toute la magie de la baguette suit un même dégradé, du **fuchsia au bleu lapis** en passant par le violet, avec des reflets lilas et des ombres indigo. Les formes magiques (rond, triangle, carré, étincelle) sont de petites gemmes éclairées en haut à gauche ; le cercle magique, le cercle guide et le trait tracé passent du fuchsia au lapis et reviennent, sans couture ; étincelles et éclairs sont lilas.
- **Utiliser** : clic droit sur une créature → le **sort de pion** « Pionificus ! » s'ouvre, sans mettre le jeu en pause.
  - Baguette en main, le clic droit sur une créature est **toujours** pour la baguette : pas d'échange avec un villageois, pas de monture, pas de nourriture (même si le sort est refusé).
  - **Clic droit dans le vide** (maintenu) : une flammèche magique part tout droit de la baguette, là où vous visez, sur **32 blocs** (~1 s). Elle s'arrête à la première créature ou au premier bloc touché ; si cette créature peut devenir un pion, le sort s'ouvre sur lui. Relâché avant, ou rien de valable touché : elle fait pschitt.

### Le sort « Pionificus ! »

1. **Charge** (0,4 s) : des formes magiques convergent vers la baguette et la créature ; un **cercle guide** pointillé apparaît autour de la créature et le curseur se place sur son bord, du côté de la main qui tient la baguette.
2. **Tracer** : maintenez le clic gauche ou droit et dessinez un cercle à main levée, n'importe où sur l'écran (le clic qui a ouvert le sort peut continuer à dessiner). Un gribouillis qui ne fait pas le tour : « Ce n'est pas un cercle : recommence ».
3. **Relâcher = lancer** : le trait devient un cercle net, centré sur la créature, puis le sort part.

| Cercle dessiné | Taille du pion (plus grande dimension) |
|---|---|
| sur le guide | **1 bloc** |
| 2× le guide | **2 blocs** (maximum) |
| plus petit | proportionnel, **0,25 bloc** minimum (pas de 0,05) |

- Le guide garde toujours la même taille à l'écran, quelle que soit la créature ou sa distance. Aucun chiffre affiché : le dessin décide.
- La caméra suit la créature de près si elle bouge. Si elle s'éloigne à plus de **30 blocs** ou sort de votre vue, le sort part aussitôt avec le cercle en cours.
- **Échap** annule (tant que le cercle n'est pas tracé) ; lâcher la baguette ou la mort de la créature aussi.
- **Transformation** : flux de formes de la baguette à la créature, puis la créature grandit ou rétrécit en gelée (écrasement / étirement, 2 s), avec sons de sort (carillons, « boing », scintillement).
- **Résultat** : la créature devient un [pion](#un-pion-est-une-figurine), invulnérable, garde son nom affiché ; vous en êtes le propriétaire. Lévitation II pendant 6,5 s. Recharge de la baguette : 0,5 s.
- **Redimensionner** : même clic droit sur un de vos pions → « Sort de redimensionnement », même tracé (couleur conservée, pas de lévitation).
- Impossible sur le Dragon de l'Ender ; sur le Wither seulement avec la règle de jeu `stevepartyTokenizeBosses`.
- **Règles du serveur** (règles de jeu, oui par défaut) : `stevepartyTokenizePlayers` (changer les joueurs en pions) et `stevepartyTokenizeHostileMobs` (les monstres : zombies, creepers…). Refusé, le sort le dit dans la barre d'action.

## Un pion est une figurine

- **Immobile et muet** : pas d'IA, aucun son, aucune animation au repos (pattes et tête au repos). Il ne se tourne que dans la direction où le plateau le déplace.
- Ne se pousse pas, ne se tient pas en laisse, ne pond pas d'œufs et ne lâche pas d'écailles.
- **Nourrir ou échanger ne fait rien** (pas de cœurs, pas d'écran d'échange d'un villageois). Tondre, brosser, traire marchent toujours.
- Mula ou [[Marchand en carton|Marchand-en-carton]] en pion : ni danse, ni voix, ni animation ; le marchand reste sorti de son carton et ne vend rien.
- **Redevenir une créature** (op) : `/data merge entity <mob> {Tokenized:0b}` : il retrouve son IA et sa voix.

## Un joueur en pion

- Le pion garde la peau du joueur, même quand il est déconnecté.
- Le sort sur un **joueur** en fait un pion avec le joueur **dedans** : il voit par les yeux du pion (un pion plus grand qu'un joueur : à hauteur d'yeux de joueur, pas en haut du géant). S'accroupir le fait sortir, à côté du pion.
- **Rangé dans un Réceptacle de Pion (Token)** par un autre joueur, il reste dedans et **voit par les yeux de celui qui le porte** ; reposé, il retrouve la vue du pion. S'accroupir le fait sortir à côté de son porteur, et il sort aussi si le porteur part.

## Nom, couleur et socle

- **Nom** : le nom personnalisé de la créature si elle en a un, sinon votre pseudo.
- **Couleur** : calculée d'après la **texture de la créature** (sa couleur dominante ; à égalité, tirage au hasard) ; à défaut, la couleur principale de son œuf d'apparition. Le nom prend cette couleur.
- **Socle** : chaque pion repose sur un socle octogonal de 3 px, teinté de la couleur du nom (gris clair si le nom n'est pas coloré). Son rayon suit la largeur du pion. Le socle se vise comme le pion : un pion énorme se clique (et se touche avec la flammèche) sur son socle, et un Trichaudron en pion par ses têtes, pour le réduire.
- **Utiliser** : clic droit avec une teinture sur le pion → recolore le nom, donc le socle (et la case de départ s'il y est lié).

## Réceptacle de Pion (l'objet, Token)

- **Obtenir** (non empilable) — recette telle qu'écrite dans le fichier :

  | | | |
  |---|---|---|
  | [Granulés de plastique](Plastique) | | |
  | Granulés de plastique | | |
  | Granulés de plastique | coffre | Granulés de plastique |
- **Utiliser** :
  - Réceptacle de Pion vide, clic droit sur un pion : il est rangé dedans (l'objet s'appelle « Réceptacle de Pion (…) » et son icône prend la couleur du nom). Seulement **votre** pion (ou en créatif / opérateur). Marche même sur une créature qui a sa propre action (le coffre d'un lama, une monture).
  - Réceptacle de Pion plein, clic droit sur un bloc : le pion réapparaît dessus, taille, propriétaire et couleur conservés.
- **Astuces** : c'est **la** façon de déplacer un pion à la main. Posez-le sur une [[case de départ|Plateau-et-cases]] pour l'inscrire à la partie.

## Déplacer un pion

- **Utiliser** : lancez un [[dé|Des]] près du pion. Le dé fait avancer un pion à **25 blocs** au plus, sans pas en cours :
  - hors partie : vos pions ou les pions sans propriétaire ;
  - en partie : seulement le pion dont c'est le tour.
  - S'il y en a plusieurs, le plus proche du dé. Départ 1,5 s après le lancer.
- Taper un pion :
  - au repos, hors partie : rappel « Pouf, j'ai été changé en pion ! Pour me déplacer, range-moi dans un « Réceptacle de Pion ». » ;
  - en mouvement : affiche les pas restants et relance un déplacement bloqué.
- Un pion ne subit aucun dégât (seuls `/kill`, le vide… l'éliminent).
- Parcours, bifurcations, cases Stop : [[Plateau et cases|Plateau-et-cases]].

## Enchantement Maître du jeu (Game Master)

- **Obtenir** : enchantement **trésor**, niveau I, uniquement sur la Baguette de pions (enclume + livre). Jamais à la table d'enchantement ni chez les bibliothécaires.

  | Source | Chance |
  |---|---|
  | coffre de manoir | 25 % |
  | évocateur tué par un joueur | 5 % |
  | illusionniste tué par un joueur | 25 % |
- **Utiliser** (baguette en main) :
  - redimensionner le pion de n'importe quel joueur ;
  - `/steveparty exclude` sur n'importe quel pion, même sans participer à la partie (voir [[Déroulement d'une partie|Deroulement-d-une-partie]]).
- **Astuces** : les opérateurs (niveau 2) ont déjà ces droits sans la baguette.
