# Objets divers

Tout ce qui ne rentre pas dans une autre page : Looting Box, [bloc de villageois](#bloc-de-villageois), chaussures, ventouse, clé, boule de grenat, enchantement Maître du jeu, catalogue.

| Objet | En bref | Obtenir |
|---|---|---|
| Boîte à butin (Looting Box) | lâche des objets quand on la frappe en sautant | établi |
| Bloc de villageois | villageois écrasé, vivant, ~70 réactions ; donne un [Marchand en carton](Marchand-en-carton) | piston |
| Chaussures de triple saut | 2e et 3e sauts plus hauts | établi |
| Ventouse (Plunger) | rend un mob muet | établi |
| Clé (Wrench) | relie les cases, montre le plateau, ouvre les blocs à cartouches | établi |
| Boule de cristal en grenat | ingrédient de la [baguette de pions](Pions) | établi |
| Enchantement Maître du jeu | pouvoirs d'arbitre sur la baguette | butin |
| Cloche de partie, Podiums, Tirelire, cartes de partie | piloter la partie à la redstone ([Déroulement d'une partie](Deroulement-d-une-partie#boucle-de-partie-pilotée-par-redstone)) | établi |
| Télescope | rejoue les nuits d'étoiles filantes pour retrouver les Mulas ([Éphéméride](Ephemeride#télescope)) | établi |
| Pièce | monnaie par défaut d'une partie | établi |
| Cartouche de coffre | désigne le coffre d'où le Contrôleur de fête paie les gains ([Déroulement d'une partie](Deroulement-d-une-partie#cartouche-de-coffre)) | établi |
| Contrôleur de mini-jeu, Cartouche de zone | l'arène d'un mini-jeu : jouer hors partie, manche d'essai, zone ([Déroulement d'une partie](Deroulement-d-une-partie#contrôleur-de-mini-jeu)) | établi |
| Catalogue de mini-jeux | range les pages de mini-jeux ([Déroulement d'une partie](Deroulement-d-une-partie)) | établi |

## Boîte à butin (Looting Box)

- **Obtenir** : 1 boîte.

  | | | |
  |---|---|---|
  | lingot d'or | [terre cuite polie](Blocs-de-construction) | lingot d'or |
  | lingot d'or | coffre | lingot d'or |
  | lingot d'or | éclat d'améthyste | lingot d'or |

- **Utiliser**
  - Clic droit avec la [clé](#clé-wrench) : un emplacement qui n'accepte qu'une **cartouche d'inventaire**, reliée à un coffre (voir [[Plateau et cases|Plateau-et-cases]]).
  - Sauter sous la boîte et la frapper de la tête : elle lâche sous elle des objets pris dans le coffre relié, selon le mode de la cartouche (tout, le suivant dans l'ordre, ou un au hasard). Les objets marqués « à retirer » sont ignorés.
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
- **Utiliser** : bottes (armure 3, robustesse 1, réparables au cuir). Sauts enchaînés à moins de 1,5 s d'écart : 2e saut ×1,5 en hauteur, 3e saut ×2, puis le cycle recommence.

## Ventouse (Plunger)

<img src="media/divers-icone-ventouse.png" width="48">

- **Obtenir** : 1 ventouse.

  | | | |
  |---|---|---|
  | | | bol |
  | | boule de slime | |
  | bâton | | |

- **Utiliser** : clic droit sur un mob : il devient muet (« Mob réduit au silence ! »). Encore une fois : il retrouve sa voix.

## Clé (Wrench)

<img src="media/divers-icone-cle.png" width="48">

- **Obtenir** : 1 clé.

  | | | |
  |---|---|---|
  | | redstone | lingot de fer |
  | | redstone | redstone |
  | redstone | | |

- **Utiliser** (détails sur [[Plateau et cases|Plateau-et-cases]])
  - Ouvre les blocs à cartouches : clic droit (Looting Box, interrupteur…), **accroupi** + clic droit pour une case ou un Routeur (le clic simple y sert à relier).
  - Relie les cases en traçant le chemin (modes Tracé, Éditer, Couper), annule / rétablit, montre le plateau et son diagnostic.
  - Démonte tout bloc en plastique d'un coup ([[Plastique|Plastique]]).

## Boule de cristal en grenat

<img src="media/divers-icone-boule-grenat.png" width="48">

- **Obtenir** : 1 boule.

  | | | |
  |---|---|---|
  | | bloc de redstone | |
  | bloc de redstone | étoile du Nether | bloc de redstone |
  | | bloc de redstone | |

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
- **Utiliser** : c'est la **Pièce** par défaut d'une partie (l'Étoile par défaut est la [Super étoile](Etoiles#super-étoile-power-star)) ; les deux se changent dans l'onglet Gains du [Contrôleur de fête](Deroulement-d-une-partie). Sert aussi à fabriquer la [face Pièces +1](Des#faces-spéciales).

## Catalogue de mini-jeux

<img src="media/divers-icone-catalogue.png" width="48"> <img src="media/divers-icone-page-mini-jeu.png" width="48">

- **Obtenir** : sans forme, livre et plume + carte + horloge + disque « otherside ».
- **Utiliser** : clic droit dans le vide : 91 emplacements pour les pages de mini-jeux. À poser dans le contrôleur de fête : voir [[Déroulement d'une partie|Deroulement-d-une-partie]].
