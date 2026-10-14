# Plastique

Blocs de construction façon jouet, en 16 couleurs, qui **flottent** : ils remontent l'eau, suivent les colonnes de bulles et emportent ce qui est posé dessus.

<img src="media/plastique-hero.jpg" width="640" alt="Blocs de plastique colorés qui flottent à la surface d'une mare">

Voir aussi : [[Tuyaux|Tuyaux]] (tuyaux de téléportation en plastique ou en verre).

## Granulés de plastique

- **Obtenir** : cuire de la **canne à sucre** au four (10 s, 0,1 XP) → 1 granulé.
- **Utiliser** : base de tous les blocs de plastique et du panneau routier ; aussi dans la [[Cartouche|Plateau-et-cases]] (2) et le [[Réceptacle de Pion|Pions]] (4).

<img src="media/plastique-recette-bloc.png" width="560" alt="Canne à sucre au four puis 4 granulés, 1 teinture et 1 éclat d'améthyste donnent 4 blocs">

## Blocs de plastique

<img src="media/plastique-couleurs.png" width="438" alt="Les 16 couleurs de bloc de plastique">

- **Obtenir** :
  - sans forme : 4 granulés + 1 teinture + 1 éclat d'améthyste → **4 blocs** de la couleur de la teinture ;
  - reteindre : 8 blocs de plastique (toutes couleurs) autour d'une teinture → **8 blocs** ;
  - 4 plots en carré 2×2 → 1 bloc.
- **Utiliser** : bloc plein, dureté 1 (comme le bambou). Plus rapide à la pioche, mais récupérable à la main. Non inflammable.
- **Textures connectées** : les blocs voisins de même couleur fusionnent en une seule pièce, avec une bordure seulement autour de la pièce. Une pièce fait au plus **4×2×4** blocs (4 en largeur sur X et Z, 2 en hauteur). En rendu vanilla, les pièces se découpent en partant du bord de la construction ; avec **Sodium / Iris**, elles suivent une **grille fixe de 4×2×4 blocs** du monde : un carré 2×2 posé à cheval sur une ligne de cette grille s'affiche en deux pièces. Une double dalle compte comme un bloc plein de sa couleur. Dalles, escaliers et murets suivent la même règle (voir plus bas).

<img src="media/plastique-pieces.jpg" width="100%" alt="Un bloc seul, un 2×2 fusionné, un pavé 4×2×4">

*1×1 → 2×2 fusionné → pavé 4×2×4 (la plus grande pièce).*

- **Astuces** : un mur long de 8 blocs donne deux pièces de 4 (avec Sodium / Iris : s'il est aligné sur la grille) ; deux couleurs voisines restent deux pièces distinctes.

<img src="media/plastique-recettes-teinture-plots-barriere.png" width="720" alt="Recettes : reteinture par 8, 4 plots en bloc, barrière">

## Plots en plastique (Plastic Stud)

- **Obtenir** : 1 bloc de plastique (sans forme) → **4 plots** de sa couleur. Reteindre : 8 plots autour d'une teinture → 8.
- **Utiliser** : petit pavé de 8×8×4 pixels, posé au **sol**, sur un **mur** ou au **plafond** (comme un bouton, sans redstone). Il n'a besoin d'aucun support et reste en place si on casse le bloc derrière. Peut être immergé (waterlogged).

## Dalles, escaliers, murets, bâtons, barrières

<img src="media/plastique-formes.jpg" width="560" alt="Toutes les formes : bloc, plot, dalle, escalier, muret, barrière, panneau routier">

| Objet | Recette | Donne |
|---|---|---|
| Dalle en plastique | `###` (3 blocs d'une couleur) | 6 |
| Escalier en plastique | `#` / `##` / `###` | 4 |
| Muret en plastique | `###` / `###` | 6 |
| Tailleur de pierre | 1 bloc → 2 dalles, 1 escalier ou 1 muret | |
| Bâton en plastique | 2 blocs de plastique (n'importe quelle couleur) l'un sur l'autre | 4 |
| Barrière en plastique | `P#P` / `P#P` (P = 4 blocs d'une couleur, # = 2 bâtons) | 3 |

- Dalles, escaliers et murets se comportent comme leurs équivalents en pierre : ils **ne flottent pas** et **coupent** les colonnes de bulles.
- **Textures connectées** aussi : deux formes de même couleur se raccordent là où leurs faces sont dans le même plan, tournées du même côté, sur toute la longueur de l'arête (dalles de même moitié côte à côte, escaliers alignés, poteaux de muret empilés, murets en ligne, dos d'escalier ou dessus de dalle haute contre un bloc plein). Sinon (côté d'une demi-dalle contre un bloc), chacune garde sa bordure. Elles comptent dans les pièces de 4×2×4.
- Les barrières se lient entre elles et aux autres barrières, et portent les panneaux routiers. Même texture connectée que les blocs : une pièce fait au plus 4 barrières de long et 2 de haut.

## Panneau routier en plastique

- **Obtenir** : un bloc de plastique au-dessus d'un granulé → **2 panneaux** de la couleur du bloc.
- **Utiliser** : plaque posée sur une barrière ou un muret (plastique ou non), ou accrochée sur le côté d'un poteau. Tourne dans 16 directions. Les pochoirs peignent dessus (voir [[Panneaux et pochoirs|Panneaux-et-pochoirs]]).
- **[[Clé à molette|Objets-divers]]** : clic droit avec la Clé à molette → plaque suivante : ronde, carrée, losange, triangle, étoile, cœur.
- Posé sans poteau, il flotte comme un plot (voir plus bas).

## Casser le plastique

- **[[Clé à molette|Objets-divers]]** : casse **tout le plastique en un coup**, même sous l'eau ou en l'air.
- **Cisailles** : vitesse 6 sur le plastique (plus rapide que la main), 1 point d'usure par bloc.
- **Pioche** : outil normal, mais pas obligatoire.
- Un bloc de plastique qui avait pris la place d'une source d'eau la rend quand on le casse (sauf dans le Nether).

## Le plastique flotte

**Ce qui flotte** :

| Objet | Flotte ? |
|---|---|
| Bloc de plastique | toujours (même sec : le magma l'attire vers le bas) |
| Plot, barrière | seulement s'ils sont dans l'eau (waterlogged) |
| Panneau routier | s'il est dans l'eau et **pas** sur un poteau |
| Dalle, escalier, muret | jamais |

- **Eau calme** : la pièce monte d'un bloc toutes les 4 ticks (5 blocs/s) jusqu'à la dernière eau calme. Un bloc ou une barrière s'arrête avec le haut au niveau de la surface. Un plot ou un panneau **sort de l'eau** et se pose à plat sur la surface. Sous un bloc qui le bloque, il se colle au plafond.
- Le plastique ne se déplace **que dans l'eau calme ou une colonne de bulles**. Il ne remplace rien d'autre et ne crée ni ne détruit d'eau.
- **Colonnes de bulles** : la pièce va deux fois plus vite que les entités.

| Source | Sens | Vitesse |
|---|---|---|
| Sable des âmes | monte | 1,4 bloc/tick (28 blocs/s) |
| Bloc de magma | descend, jusqu'à se poser sur le magma | 0,6 bloc/tick (12 blocs/s) |

- Aucune pièce (bloc, plot, barrière, panneau) ne **coupe** une colonne de bulles : elle continue au-dessus. Remplacer le sable des âmes par du magma inverse toute la colonne, pièces comprises.
- **Monter dessus** : ce qui est posé sur la pièce (joueurs, créatures, objets) monte ou descend avec elle. Ce qui se trouve sur son chemin est soulevé (en montant) ou poussé devant elle (en descendant). Elle **n'écrase jamais** personne : sans place, elle attend. Sur une pièce, un joueur va à la vitesse de la pièce, la colonne de bulles ne le freine plus.

- **Tenir une pièce** : une **chaîne** accrochée (verticale dessous, pointée vers elle de côté, ou verticale au-dessus quand le magma tire vers le bas) l'empêche de bouger. Un panneau accroché dessus, sur son côté ou dessous la retient aussi (sinon il tomberait).

- **Astuces** :
  - Un bloc au-dessus d'un sable des âmes = **ascenseur aquatique** rapide ; au-dessus du magma = descenseur.
  - Une chaîne sous le bloc = bouée ancrée. Casser la chaîne le libère.
  - Colonne de bulles + plots empilés : la colonne continue au travers, pratique pour décorer.

## Interrupteur à saut et blocs basculants

L'Interrupteur à saut (Hop Switch) fait **disparaître / apparaître** des blocs ciblés pendant une durée réglable.

<img src="media/plastique-interrupteur-etapes.jpg" width="100%" alt="Interrupteur au repos, pressé (pont disparu), puis retour">

*Repos → pressé, mode Disparaître (le pont disparaît) → retour (le pont revient, le sauteur est projeté).*

- **Obtenir** : `BSB` / `BCB` / `IRI` → 1 interrupteur (B = béton bleu, S = plaque de pression en pierre, C = horloge, I = lingot de fer, R = redstone).

<img src="media/plastique-recette-interrupteur.png" width="280" alt="Recette de l'Interrupteur à saut">

- **Cibles** : mettre une **Cartouche** dans son unique emplacement (voir [[Plateau et cases|Plateau-et-cases]]). Avant, clic droit sur chaque bloc à cibler avec la cartouche en main ; recliquer un bloc le retire de la liste.
- **Ouvrir** : clic droit avec la Clé à molette ou une cartouche en main. Le bouton de l'écran change le mode.

| Mode | À l'appui | À la fin de la durée |
|---|---|---|
| Basculer | les cibles s'éteignent ou se rallument | elles rebasculent |
| Apparaître | les cibles apparaissent (solides) | elles disparaissent |
| Disparaître | les cibles disparaissent | elles réapparaissent |

- **Utiliser** : **sauter ou tomber dessus** (n'importe quelle entité), ou lui envoyer du courant. Il reste enfoncé pendant la durée, puis remonte et **projette vers le haut** ce qui est dessus.
- **Durée** (10 s par défaut) : clic droit avec une **horloge** = cran suivant, **accroupi** + horloge = cran précédent. Crans : 0,5 · 1 · 1,5 · 2 · 2,5 · 3 · 4 à 15 (par 1 s) · 20 · 25 · 30 · 40 · 50 · 60 · 70 · 80 · 90 · 105 · 120 · 150 s, puis +/-30 s. Minimum 0,5 s.
- **Redstone** : entrée : un signal qui s'allume le déclenche. Sortie : comparateur = 15 tant qu'il est enfoncé, 0 sinon. Il n'émet pas de courant direct.
- **Astuces** : posé sur de la **laine**, le clic de l'interrupteur est silencieux. Une plateforme de plastique en mode Disparaître fait un piège ; en mode Apparaître, un pont temporaire.

**Blocs basculants** (étiquette « [Basculable] » sous le nom) :

- Par défaut : tout le plastique (blocs, plots, barrières, dalles, escaliers, murets). Le panneau routier ne l'est **pas** (il a une entité de bloc).
- Un bloc éteint est invisible, sans collision, avec une toute petite zone de sélection au centre. Il garde son état exact. Le miner prend le même temps que l'original et donne les mêmes objets (rien sans le bon outil). Les pistons et les explosions ne le touchent pas, et l'eau ne le remplit pas.
- **Ajouter des blocs** : tag de datapack `steveparty:switchable`, ou fichier serveur `config/steveparty.json`, clé `"switchableBlocks"` (ids `"minecraft:stone"` ou tags `"#minecraft:wool"`). Le fichier est relu au démarrage et à `/reload`. Les blocs avec une entité de bloc (coffres…) sont toujours ignorés.
