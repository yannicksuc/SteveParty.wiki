# Objets divers

Tout ce qui ne rentre pas dans une autre page : Looting Box, [bloc de villageois](#bloc-de-villageois), chaussures, ventouse, Clé à molette, boule de lapis, enchantement Maître du jeu, catalogue.

| Objet | En bref | Obtenir |
|---|---|---|
| Boîte à butin (Looting Box) | lâche des objets quand on la frappe en sautant | établi |
| Bloc de villageois | villageois écrasé, vivant, ~70 réactions ; donne un [Marchand en carton](Marchand-en-carton) | piston |
| Chaussures de triple saut | triple saut, glissade et saut mural ; double saut avec l'enchantement | établi |
| Ventouse (Plunger) | rend une créature muette | établi |
| Clé à molette (Wrench) | ouvre les cases, les blocs à cartouches et l'écran du Contrôleur de Party | établi |
| Boule de cristal en lapis | ingrédient de la [baguette de pions](Pions) | établi |
| Enchantement Maître du jeu | pouvoirs d'arbitre sur la baguette | butin |
| Enchantement Double saut | un saut de plus en l'air, sur les chaussures de triple saut | table d'enchantement |
| Antenne de Party, Podiums, Tirelire, cartes de Party | piloter la partie à la redstone ([Déroulement d'une partie](Deroulement-d-une-partie#boucle-de-partie-pilotée-par-redstone)) | établi |
| Télescope | rejoue les nuits d'étoiles filantes pour retrouver les Mulas ([Éphéméride](Ephemeride#télescope)) | établi |
| Pièce | monnaie par défaut d'une partie | établi |
| Contrôleur de mini-jeu | l'arène d'un mini-jeu : jouer hors partie, manche de chauffe ([Déroulement d'une partie](Deroulement-d-une-partie#contrôleur-de-mini-jeu)) | établi |
| Bulleur | des bulles qui emportent joueurs, créatures et objets, pilotables ([Bulleur](Bulleur)) | établi |
| Parachute | ralentit une chute, la sienne ou celle d'une créature ([Bulleur](Bulleur#parachute)) | établi |
| Catalogue de mini-jeux | range les pages de mini-jeux ([Déroulement d'une partie](Deroulement-d-une-partie)) | établi |

## Boîte à butin (Looting Box)

- **Obtenir** : 1 boîte.

  | | | |
  |---|---|---|
  | lingot d'or | [terre cuite polie](Blocs-de-construction) | lingot d'or |
  | lingot d'or | coffre | lingot d'or |
  | lingot d'or | éclat d'améthyste | lingot d'or |

- **Utiliser**
  - Clic droit avec la [Clé à molette](#clé-à-molette-wrench) : un emplacement qui n'accepte qu'une **Cartouche Bonus / Malus**, liée à un coffre (voir [[Plateau et cases|Plateau-et-cases]]). Le [menu de la cartouche](Plateau-et-cases#cartouches) s'affiche à droite : objets, quantités et mode se règlent sur place, comme dans une case.
  - Sauter sous la boîte et la frapper de la tête : elle lâche sous elle des objets pris dans le coffre lié, selon le mode de la cartouche (tout, le suivant dans l'ordre, ou un au hasard). Les objets marqués « à retirer » sont ignorés.
  - Un coup par saut. Après **2 coups**, la boîte se désactive **3 s** puis se recharge.
  - Sans cartouche, ou cartouche vide : boîte inactive.
- **Redstone** : un comparateur lit si une cartouche est en place.
- **Astuces** : laisser 2 ou 3 blocs d'air sous la boîte : un saut normal suffit à la frapper.

## Bloc de villageois

<img src="media/marchand-piston.jpg" width="600" alt="Piston au-dessus d'un villageois, avant et après">

Un villageois écrasé en bloc, vivant : il garde le villageois dedans et réagit à ce qui se passe autour.

- **Obtenir** : un piston (collant ou non) **tourné vers le bas**, dont le corps est **2 blocs au-dessus des pieds** d'un villageois **adulte** (tête du villageois juste sous le piston), s'étend sur lui : il devient un bloc là où étaient ses pieds (case d'air ou remplaçable seulement).
- **Il garde le villageois** : métier, niveau, échanges, expérience, nom, ragots, inventaire. L'infobulle de l'objet dit qui est dedans (« Écrasé dedans : Fermier »).
  - Le villageois suit le bloc quand il tombe, est poussé par un piston ou ramassé.
  - **Piston collant** qui se rétracte, tête contre le bloc : le villageois ressort, le même (il retrouve lit et poste de travail).
- **Casser** : sans outil, mais **1,5 s** à la main : il supplie, tremble, pleure, puis fait ses adieux et son petit fantôme s'envole. Il tombe en objet qui garde le villageois.
- **Utiliser**
  - Tombe comme du sable. Parle au joueur le plus proche (10 blocs) : posé, sous l'eau, en feu, en hauteur, entouré d'herbe ou de pierre.
  - Tomber dessus d'au moins **10 blocs** (+4 blocs par point de dureté du bloc plein en dessous : pierre 16, obsidienne 210) casse les deux blocs et révèle un [[Marchand en carton|Marchand-en-carton]]. Pas en aventure ni en spectateur. C'est un marchand neutre (système de [[boutique|Boutiques]]) : le villageois écrasé ne passe pas au marchand. Ses données ne restent que dans le bloc (reposé, ou libéré par un piston collant).

### Réactions

Environ **70 réactions**, avec **16 visages** dessinés sur le dessus, animations, sons et parfois une phrase dans la barre d'action. Une réaction plus importante interrompt la précédente ; chacune a son temps de recharge.

<img src="media/divers-villageois-visages.png" width="712" alt="Les 16 visages du bloc de villageois">

| Quand… | Il… |
|---|---|
| un joueur arrive (4,5 blocs) / repart | saute de joie / fait coucou ; « encore toi ? » s'il revient vite, boude si on part aussitôt |
| on le fixe 3 s / 9 s | rougit et détourne les yeux / concours de regard, qu'il perd |
| on s'accroupit près de lui, ou on spamme l'accroupi | louche, méfiant / salue en retour |
| on saute devant lui | saute aussi ; à force, fête du saut |
| on tient une arme / une émeraude, un diamant, de l'or / un bloc de villageois | tremble / yeux avides / crise existentielle |
| on mange, boit une potion, jette un objet, met une armure, se téléporte | bave, s'étonne, « ooh », siffle, « whoa » |
| on pose un bloc contre lui / on construit autour | « mon espace ! » / approuve |
| clic droit main vide | « hmm ? » ; **5 clics en 3 s** : agacé ; **10 en 5 s** : il voit des étoiles |
| clic droit avec émeraude / nourriture / pain, carotte, patate, betterave / chair putréfiée… / fleur | tourne de joie / grignote / cœurs / « beurk » / renifle et rougit ; sinon il refuse |
| frappé (aventure) ou touché par un projectile | « aïe » ; 3 coups en 4 s : râle ; 6 en 6 s : s'évanouit ; boule de neige : grelotte |
| on marche dessus / on atterrit de haut | « ouf » / crêpe |
| un joueur se blesse, meurt / un monstre meurt | grimace / pleure / applaudit |
| nuit sans personne / matin | bâille et s'endort (ronfle, parle en dormant ; réveillé en sursaut) / s'étire |
| pluie / éclair | ronchonne et s'ébroue / panique |
| zombie ou illageois / zombie villageois / chat / golem de fer / villageois / marchand ambulant | panique / « cousin ?! » / cœurs / son héros / commérages / jaloux |
| cloche ou corne de chèvre / bloc musical / jukebox / feu d'artifice / explosion | se cache / hoche la tête en rythme / **danse** (déchaîné sur Pigstep) / émerveillé / soufflé |

- Quand rien ne se passe : regarde autour, siffle, éternue, a le hoquet… rarement une pirouette, un breakdance ou un déguisement en pierre.
- Clins d'œil : clic droit avec un **bloc d'émeraude** (jackpot) ; le **64e** clic droit de sa vie ; « hmm » écrit dans le chat près de lui : il répond.
- **Commande** (op) : `/villagerblock <pos> react <réaction>` joue une réaction tout de suite (recharge ignorée, noms proposés par l'autocomplétion : `greet`, `dizzy`, `faint`…) ; `/villagerblock <pos> mode <none|sleep|dance|dance_funky>`.

## Chaussures de triple saut (Triple Jump Shoes)

- **Obtenir** (sans forme) : bottes en cuir + patte de lapin + 2 boules de slime.
- **Utiliser** : bottes (armure 3, robustesse 1, réparables au cuir).
  - **Triple saut** : ressauter en courant dans les 0,3 s après l'atterrissage (garder [Saut] enfoncé suffit). 1er saut normal (1,25 bloc), 2e ×1,5 (~2,6 blocs, petit nuage de poussière), 3e ×2 (~4,3 blocs, gerbe et anneau de fumée au sol), puis le cycle recommence. Un saut en retard ou sur place, un coup reçu, l'eau ou la lave, s'accroupir : retour au 1er saut.
  - **Glissade** : en l'air, sauter contre un mur colle au mur en redescendant : la chute est freinée (~2 blocs/s).
  - **Saut mural** : [Saut] pendant la glissade (ou juste après) repousse du mur vers où l'on regarde, toujours en s'éloignant du mur (regarder le mur : saut droit en arrière). Enchaînable entre deux murs ; pas deux fois de suite sur la même face de mur sans toucher le sol ou un autre mur. Pas sur les échelles, lianes, échafaudages, ni accroupi.
  - **Double saut** (enchantement *Double saut*) : [Saut] en l'air donne un saut de plus (~1,7 bloc, anneau de fumée), rendu à l'atterrissage ou au contact d'un mur.
  - Pas de dégâts de chute injustes : la chute compte depuis l'endroit où le saut boosté, le double saut, la glissade ou le saut mural a commencé.

### Enchantement Double saut

- **Obtenir** : table d'enchantement (sur les chaussures de triple saut ou un livre), enclume. Niveau max I.
- **Effet** : sur les chaussures de triple saut seulement, un double saut (voir ci-dessus).

## Ventouse (Plunger)

<img src="media/divers-icone-ventouse.png" width="48">

- **Obtenir** : 1 ventouse.

  | | | |
  |---|---|---|
  | | | bol |
  | | boule de slime | |
  | bâton | | |

- **Utiliser** : clic droit sur une créature : elle devient muette (« Créature réduite au silence ! »). Encore une fois : elle retrouve sa voix.

## Clé à molette (Wrench)

<img src="media/divers-icone-cle.png" width="48">

- **Obtenir** : 1 Clé à molette.

  | | | |
  |---|---|---|
  | | redstone | lingot de fer |
  | | redstone | redstone |
  | redstone | | |

- **Utiliser** (détails sur [[Plateau et cases|Plateau-et-cases]])
  - Ouvre les blocs à cartouches : clic droit (Looting Box, interrupteur, case, Aiguilleur…).
  - Ouvre l'écran du Contrôleur de Party ; règle podiums et mâts d'arrivée.
  - Accroupi + clic droit : copie les réglages d'un bloc, puis les colle sur les blocs du même type ([détails](Plateau-et-cases#copier-les-réglages)).
  - Main vide sur un bloc qui ne s'édite qu'à elle : « S'édite avec la Clé à molette » dans la barre d'action.
  - Les liens entre cases se peignent au [Pinceau lieur](Plateau-et-cases#pinceau-lieur), qui montre aussi le plateau.
  - En main, montre les [Bulles d'apparition](Plateau-et-cases#bulle-dapparition) autour.
  - Démonte tout bloc en plastique d'un coup ([[Plastique|Plastique]]).

## Bulle d'apparition (Spawn Bubble)

- **Obtenir** : un bloc de verre posé sur un [Bulleur](Bulleur) donne 1 Bulle.
- **Utiliser** : posée près d'une case à créature et liée au [Pinceau lieur](Plateau-et-cases#lier-les-cases), la créature de la case y apparaît, tournée dans son sens. Main vide : son menu (« à l'arrivée » ou « toujours visible », hauteur de −4 à +8 blocs) ; accroupi : la tourner. Une bulle de savon flotte au-dessus de sa plaque : une flèche dedans, ou la miniature de la créature liée. Détails : [Bulle d'apparition](Plateau-et-cases#bulle-dapparition).

## Boule de cristal en lapis

<img src="media/divers-icone-boule-lapis.png" width="48">

- **Obtenir** : 1 boule.

  | | | |
  |---|---|---|
  | | bloc de lapis-lazuli | |
  | bloc de lapis-lazuli | Party Star | bloc de lapis-lazuli |
  | | bloc de lapis-lazuli | |

- **Utiliser** : seul usage, la baguette de pions (boule / bloc d'or / bâton de blaze, en colonne). Voir [[Pions|Pions]].

## Enchantement Maître du jeu (Game Master)

<img src="media/divers-icone-baguette.png" width="48">

- **Obtenir** : trésor, jamais à la table d'enchantement ni chez les bibliothécaires. Livre enchanté trouvé :

  | Source | Chance |
  |---|---|
  | coffre de manoir | 25 % |
  | évocateur tué par un joueur | 5 % |
  | illusionniste tué par un joueur | 25 % |

- **Utiliser** : à l'enclume, sur la **baguette de pions** uniquement (niveau 1). La baguette permet alors :
  - de régler la taille du pion d'un autre joueur ;
  - `/steveparty exclude <pion>` sur n'importe quel pion d'une partie à moins de 100 blocs, sans y participer.

## Pièce

- **Obtenir** : 1 pépite d'or → 1 Pièce (établi, sans forme ; pas de recette inverse).
- **Utiliser** : c'est la **Pièce** par défaut d'une partie (l'Étoile par défaut est la [Party Star](Etoiles#party-star)) ; les deux se changent dans l'onglet Gains du [Contrôleur de Party](Deroulement-d-une-partie). Sert aussi à fabriquer la [face Pièces +1](Des#faces-spéciales).

## Catalogue de mini-jeux

<img src="media/divers-icone-catalogue.png" width="48"> <img src="media/divers-icone-page-mini-jeu.png" width="48">

- **Obtenir** : sans forme, livre et plume + carte + horloge + disque « otherside ».
- **Utiliser** : clic droit dans le vide : 91 emplacements pour les pages de mini-jeux. À poser dans le Contrôleur de Party : voir [[Déroulement d'une partie|Deroulement-d-une-partie]].
