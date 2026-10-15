# Mât d'arrivée (Goal Pole)

Un socle qui compte les points, des segments de mât empilés dessus, un drapeau au sommet : sautez au sommet, marquez, et le drapeau affiche où en est la partie.

<p>
<img src="media/mat-hero-mat-complet.jpg" width="220" alt="Mât d'arrivée de cinq segments à drapeaux teints dans une prairie">
<img src="media/mat-descente-drapeaux.gif" width="200" alt="But atteint : les drapeaux descendent le long du mât">
</p>

---

## Le montage

<img src="media/mat-montage-etapes.jpg" width="100%" alt="Le socle seul, puis un segment avec drapeau, puis trois segments">

*Socle seul → 1 segment + drapeau → 3 segments.*

| Bloc | Recette (établi) | Donne |
|---|---|---|
| **Socle de mât d'arrivée** | `B.B` / `BSB` / `IRI` : B = Brique, S = Capteur sculk, I = Lingot de fer, R = Redstone | 1 |
| **Mât d'arrivée** (un segment) | `G` / `I` / `I` en colonne : G = Lingot d'or, I = Barreaux de fer | 1 |
| **Drapeau** | `W..` / `WW.` : W = n'importe quelle laine (voir [Drapeaux](#les-drapeaux)) | 1 |

- **Utiliser** : posez le socle, puis empilez autant de segments que vous voulez dessus. Toute la colonne appartient au socle du dessous. Un segment ajouté reprend les réglages de la colonne.
- Le segment du haut porte la boule dorée et le **drapeau** : un mât neuf arrive avec son drapeau rouge, en haut, tourné vers vous. Les segments ajoutés dessus le font monter (un seul drapeau par mât).
- Un segment ne se pose **que sur un socle** ou sur un autre segment ; ailleurs, un message le rappelle.
- Le socle se règle à la **[[Clé à molette|Objets-divers]]** (clic droit). Sans Clé à molette, un message le rappelle.
- Accroupi + clic droit avec la Clé : [copie ses réglages](Plateau-et-cases#copier-les-réglages) sur d'autres socles.

## Atterrir au sommet

- **Utiliser** : atterrissez sur le haut d'un segment.
  - **« +1 ♥ »**, une vie bonus : texte vert au-dessus du joueur, **1 cœur doré** (Absorption, 2 points) pendant **10 s**. L'absorption déjà présente est gardée.
  - **Aucun dégât de chute** sur le mât.
  - Le personnage se retourne **tête en bas**, bras levé, et la caméra à la 1re personne se retourne aussi, tant qu'il est au sommet (bloc sous les pieds ou celui d'en dessous). Pas pendant l'escalade.
  - Son d'arrivée, et **+1** au score `steveparty:landed_on_pole` (tous les mâts confondus).
- Rester debout ou sautiller sur place ne compte pas : il faut quitter le mât plus de **2 s** (40 ticks) pour qu'une nouvelle arrivée compte.
- Arrivée non comptée : un message dans la barre d'action dit pourquoi (socle en pause, objectif inconnu, socle lié à aucun mini-jeu, mini-jeu lié pas en cours, joueur non suivi).

<p>
<img src="media/mat-message-pause.jpg" width="440" alt="Vue renversée et message « Socle en pause : arrivée non comptée »">
</p>

## Le socle : qui marque, et comment

<img src="media/mat-ecrans.jpg" width="100%" alt="Écran du socle et écran du mât">

*Écran du socle · écran du mât.*

**Points** (colonne de gauche)

| Les points viennent de | Effet |
|---|---|
| **Arrivées sur ses mâts** (défaut) | 1 point par arrivée sur les mâts **de ce socle**. Chaque plateau compte ses propres arrivées. |
| **Un critère du tableau des scores** | Un joueur suivi marque 1 point chaque fois que le critère augmente pour lui (l'écran le dit pour chaque préréglage : « 1 point par saut », « 1 point par centimètre parcouru »...). Préréglages : arrivées sur n'importe quel mât, sauts, morts, joueurs tués, éliminations, `dummy` (commandes seulement). Tout autre critère valide est accepté. |

| Joueurs suivis | Qui compte |
|---|---|
| **Les joueurs de la partie** | Socle **lié à une Page de mini-jeu** (cliqué avec la page, ou touché par un podium lié) : les joueurs du mini-jeu de cette page, où que soit la partie qui le joue, même dans une autre dimension ; si aucune partie ne joue ce mini-jeu, personne ne compte. **Sans page liée** : personne ne compte ; l'écran le montre (page barrée de rouge, « Lié à aucun mini-jeu : relie-le au Pinceau lieur », « personne ne compte ») et le rappelle dans la barre d'action quand on choisit ce mode. On lie le socle page en main ou au [Pinceau lieur](Deroulement-d-une-partie) depuis le Contrôleur de mini-jeu. |
| **Tous les joueurs** | Tout le monde. |
| **Joueurs à proximité** | À moins de N blocs du socle au moment où ils marquent (**1 à 256**, défaut **16**). |
| **Avancé : un sélecteur** | Sélecteur ou nom de joueur, comme dans les commandes (`@a[team=red]`, `@p`, `Steve`). Vérifié pendant la frappe ; `@s` refusé. |

- **Lien avec le mini-jeu** : un socle posé contre un podium lié à une Page de mini-jeu suit d'office « les joueurs de la partie », sinon « tous les joueurs ». Les points d'un socle lié reviennent à **0 quand son mini-jeu démarre**.
- Chaque point gagné fait apparaître un **+N** rouge au-dessus du socle.
- Commandes : les points sont copiés dans l'objectif `steveparty_X_Y_Z` (coordonnées du socle ; nom de la dimension ajouté hors Overworld). `/scoreboard players set` dessus change les points. Casser le socle supprime ses objectifs.
- Bas de l'écran : total actuel et état (**● compte** / **⏸ en pause**). Entrée valide, Échap annule.

## Le but du mât

<img src="media/mat-encoches.jpg" width="200" alt="Encoches dorées et verte d'un mât à but par segment">

- **Utiliser** : Clé à molette sur un segment. Le mât s'allume quand le **total du socle** est `<`, `≤`, `=`, `≥` ou `>` à une valeur. Défaut : **au moins 1**.
- Valeur : saisie, boutons **−/+**, molette ou flèches (Maj : ±10).
- **Un seul but pour tout le mât** (défaut) : réglé depuis n'importe quel segment.
- **Un but par segment (avancé)** : chaque segment a son propre but et son propre signal. Réglez chacun à la Clé à molette. Une **encoche** sur chaque segment le signale : dorée, **verte** quand son but est atteint.
- **Points de qui** : « But : le total de tous » (les points de tous les joueurs additionnés) ou « **But : par joueur** » : chaque joueur a son propre but ; quand ses points l'atteignent, le mât se déclenche une fois pour lui (une impulsion au comparateur) et il prend la plus haute place libre des [podiums](Deroulement-d-une-partie#podiums) liés au socle (qui le touchent, ou liés à la même Page de mini-jeu).
- But atteint : double carillon, une fois par mât (au segment le plus haut qui l'atteint).

## Ce que montre le mât

<p>
<img src="media/mat-progression-jour.jpg" width="330" alt="Progression ✔ 5 / 5, 2 / 3 et 0 / 1 au-dessus des mâts">
<img src="media/mat-progression-nuit.jpg" width="330" alt="Les mêmes mâts de nuit, boules allumées">
</p>

- **« 3 / 5 »** flotte au-dessus de la boule, visible à **16 blocs**. **✔** et texte vert quand le but est atteint.
  - `>` 5 affiche « / 6 ». `<` et `≤` affichent « 3 · inférieur à 5 ».
  - Un but par segment : vise le plus petit but pas encore atteint.
- **Boule allumée** : pleine lumière et halo qui respire tant que le but du segment du haut est atteint, avec un éclat d'1 s au moment où il l'est.

<p>
<img src="media/mat-details-cle.jpg" width="260" alt="Détails affichés avec la Clé à molette en main">
<img src="media/mat-socle-ports.jpg" width="400" alt="Panneau du socle avec la Clé à molette en main : prise arrière, autres côtés, comparateur">
</p>

- **Clé à molette en main** (à 10 blocs, en regardant la colonne) :
  - au-dessus du mât : le but (ou celui de chaque segment, 8 lignes max, ✔ si atteint), les joueurs suivis, les 3 meilleurs scores ;
  - près du socle : état et total, la prise arrière, « Autres côtés : impulsion = remise à 0 », le mode du comparateur ;
  - un mât sans socle affiche « Pas de socle sous ce mât ».

## Redstone

| Port | Réglage | Effet |
|---|---|---|
| **Prise arrière** (entrée) | **Signal = pause** (défaut) | Signal présent : rien n'est compté, points et sorties restent. |
| | **Ignorée** | Compte toujours. |
| | **Remise à zéro** | Compte toujours ; une impulsion remet les points à 0 et vide les podiums liés au socle. |
| **Tous les autres côtés** (entrée : avant, gauche, droite, dessus, dessous) | – | Front montant : tous les points à **0** (un signal continu ne remet à 0 qu'une fois). |
| **Comparateur sur le socle** (sortie) | **Une impulsion par point** (défaut) | Signal 15 pendant 2 ticks à chaque point. |
| | **Progression (0-15)** | Progression vers le but du segment posé sur le socle : 0 au départ, 15 atteint. Proportionnelle pour `≥`, `=` et `>` ; tout ou rien pour `<` et `≤`. |
| **Comparateur sur un segment** (sortie) | – | **15** tant que son but est atteint, sinon 0. |

- Le socle n'a qu'une marque : la **prise arrière**, en bas du dos, qui s'allume en rouge quand elle reçoit un signal.
- Bouton **Remettre à 0** dans l'écran : les points reviennent à 0 à la validation.
- Pause et reprise jouent un son de balise (sauf en mode « ignorée »). La remise à 0 fait un clic.

## Les drapeaux

<p>
<img src="media/mat-drapeau-vent.gif" width="260" alt="Drapeau qui flotte puis une rafale">
<img src="media/mat-drapeaux-teints.jpg" width="400" alt="Rangée de drapeaux teints">
</p>

- **Obtenir** : `W..` / `WW.` avec 3 laines. **La couleur de la laine fait celle du drapeau** ; plusieurs couleurs se mélangent comme la teinture d'armure en cuir. 3 laines rouges : le drapeau rouge classique.
- **Teindre** : drapeau + 1 à 8 teintures, n'importe où dans la grille. On peut reteindre sans fin, chaque mélange donne une nouvelle nuance. L'infobulle donne la couleur (« Couleur : Bleu » ou « #4A7BC0 » pour un mélange).
- Un drapeau teint reprend les couleurs de la laine de sa teinture (ressources incluses).

<p>
<img src="media/mat-drapeaux-couleurs.png" width="440" alt="Les drapeaux de toutes les couleurs dans l'inventaire">
</p>

| Action (main principale) | Effet |
|---|---|
| Main vide sur une face du mât | Tourne le drapeau vers cette face. |
| Teinture sur le mât | Reteint son drapeau (1 teinture, seulement si la couleur change). |
| Cisailles | Retirent le drapeau, qui tombe avec sa couleur. Sans drapeau, le mât n'affiche pas son objectif. |
| Drapeau sur un mât sans drapeau | L'accroche en haut, tourné vers la face cliquée. Sur un mât qui en a un : le tourne, sans consommer. |
| Casser le segment du drapeau | Le drapeau tombe avec sa couleur ; le segment revient **sans drapeau** (« Sans drapeau » dans l'infobulle) et n'en apporte plus une fois reposé. |

- Tout segment du mât marche : le drapeau est toujours celui du haut.

- **Vent** : ondulation permanente, et des rafales (environ une toutes les 11 s, 1,3 à 2,4 s chacune) qui balaient les drapeaux d'une même zone de 16×16 blocs l'un après l'autre. Identique pour tous les joueurs. Drapeaux dessinés jusqu'à 128 blocs.
- Compatible avec les shaders Iris.

### Descente du drapeau

<p>
<img src="media/mat-anneau-corde.jpg" width="200" alt="Anneau resté en haut et corde jusqu'aux drapeaux">
<img src="media/mat-descente-drapeaux.gif" width="200" alt="Les drapeaux descendent et rebondissent">
</p>

- **But atteint** : le drapeau glisse jusqu'en bas du mât, rebondit un peu et s'empile sur les drapeaux en dessous. Il remonte, plus lentement, si le but n'est plus atteint (remise à 0).
- Un **anneau** reste en haut, lié au drapeau par une **corde**.
- Son de moulinet à la descente et à la montée (à 24 blocs).

### Option « un cran par point »

<p>
<img src="media/mat-cran-0.jpg" width="160" alt="0 / 6 : drapeaux en haut">
<img src="media/mat-cran-3.jpg" width="160" alt="3 / 6 : drapeaux à mi-chemin">
<img src="media/mat-cran-6.jpg" width="160" alt="6 / 6 : drapeaux en bas, boule allumée">
</p>

- Dans l'écran du mât : **« Drapeau : un cran par point »** au lieu de « descend au but atteint ». Réglage de tout le mât.
- Le drapeau descend au prorata du but : à mi-hauteur à mi-chemin, en bas au but. Tout ou rien pour `<` et `≤`.

## Astuces

- Un plateau = un socle : chacun compte ses propres arrivées, sans configuration.
- Comparateur sur un segment + porte ou piston : l'arrivée s'ouvre quand le but est atteint. En mode par segment, un comparateur par palier.
- Progression (0-15) sur le socle + ligne de lampes : une jauge de score.

