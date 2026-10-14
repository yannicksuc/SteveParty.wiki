# Mula

Petite créature d'étoile volante. Elle mange la nourriture de sa couleur, grossit, éclate en étoile filante et renaît plus loin. Apprivoisée, elle vous suit comme un ballon.

<img src="media/mula-hero.jpg" width="720" alt="Six Mulas des six couleurs flottant dans une prairie">

▶ [Vidéo de présentation](media/mula-showreel.mp4) · Voir aussi : [[Mula et Forge à dés|Mula-et-Forge]] · [[Éphéméride|Ephemeride]]

## Obtenir

- **Œuf d'apparition de Mula** (onglet créatif **Steve Party : créatures** ; icône dessinée dont les étoiles scintillent une à une) : couleur tirée au hasard, bleu / rouge / vert / jaune / violet à parts égales, **noir 1 chance sur 100**.
- **Éphéméride** (nuit d'étoiles filantes) : des groupes de 3 à 5 Mulas tombent du ciel, voir [[Éphéméride|Ephemeride]]. Le [Télescope](Ephemeride#télescope) aide à retrouver où ils sont descendus.
- Pas d'apparition naturelle ailleurs. Pas de reproduction.

## Les 6 couleurs

| | Couleur | Fragment d'étoile (apprivoiser) | Particularité |
|---|---|---|---|
| <img src="media/mula-fragment-blue.png" width="32"> | Bleu | Fragment d'étoile bleu | — |
| <img src="media/mula-fragment-red.png" width="32"> | Rouge | Fragment d'étoile rouge | — |
| <img src="media/mula-fragment-green.png" width="32"> | Vert | Fragment d'étoile vert | — |
| <img src="media/mula-fragment-yellow.png" width="32"> | Jaune | Fragment d'étoile jaune | — |
| <img src="media/mula-fragment-purple.png" width="32"> | Violet | Fragment d'étoile violet | — |
| <img src="media/mula-fragment-black.png" width="32"> | Noir | Fragment d'étoile noir | Rare (1 %), halo blanc, lâche **1 seul** fragment en éclatant et s'envole à **500-2000 blocs** |

## Nourrir

Une Mula mange **uniquement ce qui est de sa couleur ET comestible**. Son infobulle porte l'étiquette « [Nourriture de Mula : <couleur>] », sous le nom.

| Couleur | Nourriture (points = nutrition vanilla) | Graines (2 pts chacune) |
|---|---|---|
| Bleu | Morue crue (2), morue cuite (5), poisson tropical (1) | — |
| Rouge | Pomme (4), baies sucrées (2), saumon cru (2), saumon cuit (6), bœuf cru (3), mouton cru (2) | Graines de betterave, cosse de sarracénie |
| Vert | Tranche de pastèque (2), pomme de terre empoisonnée (2) | Graines de blé, graines de torchiflore |
| Jaune | Pomme dorée (4), pomme dorée enchantée (4), carotte dorée (6), fiole de miel (6), pomme de terre cuite (5), pain (5), baies lumineuses (2) | Graines de citrouille |
| Violet | Fruit de chorus (4), betterave (1), soupe de betterave (6) | — |
| Noir | Algue séchée (1), cookie (2), ragoût de champignons (6), ragoût de lapin (10), steak (8), mouton cuit (6) | Graines de pastèque |

- **Potions** (à boire) : mangées par la Mula dont la couleur est la plus proche de celle du liquide (liquide très sombre = noir). Valeur = somme sur les effets de **minutes × (niveau × 2)** ; un effet instantané compte 1 minute. Ex. Force II 1:30 → 1 × (2 × 2) = **4**. La fiole vide revient au joueur. Une fiole d'eau (sans effet) est refusée.
- **Utiliser** : clic droit avec l'aliment → la barre d'action affiche `Satiété : X/40 - <objet> : +N`. 1 repas par seconde max.
- Tout le reste (colorant, minerai, mauvaise couleur, repas trop rapide) : elle secoue la tête. Elle dit pourquoi dans la barre d'action : « Ça ne se mange pas » (rien qu'une Mula mange), ou « Je n'aime pas les nourritures de cette couleur » (la nourriture d'une autre couleur, sans jamais dire laquelle).
- Un joueur à moins de 5 blocs qui tient sa nourriture : elle se tourne vers lui, les yeux brillants.

<img src="media/mula-potion-1-donnee.jpg" width="240"> <img src="media/mula-potion-2-absorbee.jpg" width="240"> <img src="media/mula-potion-3-apres.jpg" width="240">

*Potion de sa couleur : donnée → absorbée en lumière → fiole vide rendue.*

## Grossir et éclater

- Satiété max : **40**. La taille suit la satiété : ×1 à vide → **×3** pleine.
- **Halo** à sa couleur (blanc pour la noire), qui enfle doucement à chaque repas et battement ; ses lumières intérieures (les repas absorbés) restent au centre du corps.
- Au-delà de **70 %** (28/40), une grosse Mula ne **tremble** que si un joueur est à moins de **2 blocs** ou juste après un repas (~4 s) ; sinon le battement et le halo annoncent seuls l'éclatement.
- À 40 : elle **éclate**, lâche **64 fragments d'étoile** de sa couleur (noire : **1**), puis part en **étoile filante**.
- L'étoile vole 4 à 10 s et retombe à **100-400 blocs** (noire : **500-2000**), dans une direction au hasard ; plus l'arc est haut, plus c'est loin.
- **Renaissance** là où l'étoile atterrit, dès que le chunk est chargé : même Mula (couleur, propriétaire, nom), ventre vide, 2,5 blocs au-dessus du sol. Survit aux redémarrages.
- Au plus **4 renaissances par seconde**, et **256 Mulas sauvages** en attente par dimension : au-delà, une Mula sauvage qui éclate ne renaît pas. Une Mula sauvage dont le chunk reste déchargé un jour Minecraft après l'atterrissage est oubliée. Une Mula apprivoisée ou nommée renaît toujours.
- Si elle vit à une [[Forge à dés|Forge-a-des]] active : l'étoile fait une petite boucle et retombe à 2-4 blocs de la forge (voir [[Mula et Forge à dés|Mula-et-Forge]]).

<img src="media/mula-repas-etapes.jpg" width="100%" alt="Mula vide, pleine (×3), puis qui éclate">

*Vide → pleine (×3) → éclatement.*

<img src="media/mula-etoile-filante.gif" width="440" alt="La Mula éclate en étoile filante et renaît plus loin">

**Astuces**
- 64 fragments par Mula pleine : la meilleure source de fragments d'étoile.
- Les aliments à forte valeur (steak 8, ragoût de lapin 10, longues potions) la remplissent en quelques clics.

## Apprivoiser

- **Utiliser** : clic droit sur une Mula sauvage avec un **[[fragment d'étoile|Etoiles]] de sa couleur**. 1 fragment consommé, **1 chance sur 3**.
- Réussi : cœurs, anneau d'étincelles, petite danse de joie. Raté : fumée, elle se cache timidement.
- Sur une Mula déjà apprivoisée, le fragment n'est pas consommé.

<img src="media/mula-apprivoisement-etapes.jpg" width="100%" alt="Apprivoisement raté (fumée), réussi (cœurs), joie">

*Raté (fumée) → réussi (cœurs) → joie.*

## Mula apprivoisée

- **Assis / debout** : le propriétaire fait clic droit main vide (ou avec un objet qu'elle ne mange pas, fragment compris). Elle s'assoit, somnole ; frappée, elle se relève.
- **Suivre** : flotte à ~2 blocs au-dessus du propriétaire, accélère quand il s'éloigne, se téléporte au-delà de **20 blocs**.
- **Orbite** : propriétaire immobile **3 s** → elle tourne lentement autour de sa tête (rayon 1,7 bloc). Elle repart dès qu'il bouge.

<img src="media/mula-assis-1-assis.jpg" width="240"> <img src="media/mula-assis-2-somnole.jpg" width="240"> <img src="media/mula-assis-3-debout.jpg" width="240">

*S'asseoir → somnoler → se relever.*

<img src="media/mula-orbite.gif" width="440" alt="Mula qui tourne autour de son propriétaire immobile">

## Comportements (Mulas sauvages)

Actifs seulement si un joueur est à moins de 48 blocs.

| Comportement | Ce qui se passe |
|---|---|
| **Nuées** | Petits groupes : chacune suit sa voisine (de préférence de sa couleur). ▶ [Vidéo](media/mula-nuee.mp4) |
| **Curiosité** | Joueur à moins de 10 blocs avec des fragments d'étoile ou sa nourriture : elle approche à 2,6 blocs, à 1,8 si vous restez immobile 2 s, recule à 4,5 si vous sprintez. ▶ [Vidéo](media/mula-curiosite.mp4) |
| **Ciel de nuit** | La nuit, elle monte à 10-18 blocs du sol et scintille avec les autres. |
| **Perchoir de l'aube** | De l'aube au milieu de matinée, elle redescend se poser sur une fleur ou une touffe d'herbe (8 blocs autour), endormie. ▶ [Vidéo](media/mula-perchoir-aube.mp4) |
| **Jeu** | Deux Mulas proches se poursuivent en spirale 4,5-7 s, puis sautillent. ▶ [Vidéo](media/mula-jeu.mp4) |
| **Timidité** | Frappée : elle fuit, se cache (derrière son propriétaire si apprivoisée, sinon dans des feuilles ou derrière un bloc), jette un œil, revient (~6 s). ▶ [Vidéo](media/mula-timide.mp4) |
| **Objets brillants** | Fragments ou sa nourriture au sol, bloc de fragments d'étoile, Forge à dés, noyau de gravité (7 blocs) : elle tourne autour ~7 s, puis l'ignore 1 min. Elle ne ramasse jamais rien. ▶ [Vidéo](media/mula-brillant.mp4) |

Elle joue aussi de petites animations au hasard toutes les 8 à 25 s (regarder autour, pencher la tête, pirouette, salto, orbite d'étoiles, bâillement…).

<img src="media/mula-ciel-nocturne.gif" width="440" alt="Mulas qui scintillent haut dans le ciel de nuit">

## Envol nocturne en laisse

La nuit, des Mulas tenues **en laisse** par un joueur peuvent l'emporter dans le ciel, comme des ballons.

- Portance de chaque Mula selon sa satiété : **> 60 %** = 1 · **> 30 %** = 0,5 · sinon = 0,34.
- Emporté quand le total atteint **1** : une grosse Mula, deux à moitié pleines, ou trois de n'importe quelle taille.
- Monte jusqu'à **12 blocs** au-dessus du sol (jamais plus de 20), dérive lentement, sans pilotage. Portance ≥ 2 : montée plus rapide.
- Seulement la nuit, dans une dimension avec ciel, jamais au-dessus du vide, pas en vol créatif.
- Lâcher la laisse, une Mula qui éclate, portance insuffisante ou le lever du jour : **chute lente** jusqu'au sol. Aucun dégât de chute.
- Une Mula en laisse attachée à une barrière flotte au-dessus du nœud en tirant vers le haut.

<img src="media/mula-envol-nocturne.gif" width="440" alt="Joueur emporté dans la nuit par trois Mulas en laisse">

## Immunités et physique

- Aucun dégât de : chute, collision en vol, suffocation, entassement, noyade, feu, lave, bloc de magma, feu de camp, autre Mula.
- 30 PV. Elle n'est pas solide : on ne peut pas se tenir dessus, les Mulas se traversent.
- Si elle grossit dans un bloc, elle remonte doucement pour en sortir.

## Sons

Voix d'Allay, légèrement différente pour chaque Mula. Au quotidien, elle scintille toutes les **2,5 à 7 s** (**8 à 16 s** au repos) : carillons, petits arpèges, pépiements, bulles. Repas : son d'Allay qui prend un objet puis carillon d'améthyste. Refus : petit son grave. Éclatement : cri aigu + scintillement de feu d'artifice. Apprivoisement / renaissance : son d'Allay joyeux + carillon.

## Hôte de l'étoile

Sur le plateau, une Mula attend avec l'étoile sur la [case Étoile](Plateau-et-cases#case-étoile) qui l'a, toute la partie, en jouant avec ; elle la présente au pion qui l'atteint, danse et la lance au joueur s'il l'achète (une autre Mula l'attend alors sur sa nouvelle case), ou se montre déçue puis attend de nouveau. Sur une Bulle « toujours visible », les Mulas des cases sans l'étoile dorment. C'est un hologramme de case : rien de sa vie de Mula sauvage (ni faim, ni apprivoisement, ni danse autour d'une forge), jamais sauvegardée.

## Commandes (op, niveau 2)

| Commande | Effet |
|---|---|
| `/mula <cibles> play <animation>` | Joue une animation |
| `/mula <cibles> interact <joueur>` | Comme un clic droit du joueur avec ce qu'il tient |
| `/mula <cibles> tame <joueur> <true\|false>` | Tentative d'apprivoisement au résultat forcé |
| `/mula ephemeride start` · `nearest` | Voir [Éphéméride](Ephemeride) |
| `/mula rebirths` | Nombre de Mulas en attente de renaissance dans la dimension |
| `/mula rebirths clear` | Annule toutes ces renaissances (après un `/kill`, rien ne revient) |
