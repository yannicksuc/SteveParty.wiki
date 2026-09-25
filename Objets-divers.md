# Objets divers

Tout ce qui ne rentre pas dans une autre page : téléportation, Looting Box, bloc de villageois, chaussures, ventouse, clé, boule de grenat, enchantement Maître du jeu, catalogue.

<img src="media/divers-hero.jpg" width="660">

*Plateforme de téléportation et son livre, Looting Box, Bloc de villageois, chaussures de triple saut.*

| Objet | En bref | Obtenir |
|---|---|---|
| Plateforme de téléportation | téléporte le joueur qui marche dessus | établi |
| Livres « Here we go » / « Here we come » | règlent la plateforme | établi |
| Boîte à butin (Looting Box) | lâche des objets quand on la frappe en sautant | établi |
| Bloc de villageois | villageois compressé, donne un [Marchand caché](Marchand-cache) | piston |
| Chaussures de triple saut | 2e et 3e sauts plus hauts | établi |
| Ventouse (Plunger) | rend un mob muet | établi |
| Clé (Wrench) | ouvre les blocs à cartouches, relie les cases | établi |
| Boule de cristal en grenat | ingrédient de la [baguette de jetons](Pions) | établi |
| Enchantement Maître du jeu | pouvoirs d'arbitre sur la baguette | butin |
| Catalogue de mini-jeux | range les pages de mini-jeux ([Déroulement d'une partie](Deroulement-d-une-partie)) | établi |

## Plateforme de téléportation (Teleportation Pad)

- **Obtenir** : 1 plateforme.

  | | | |
  |---|---|---|
  | | | |
  | lingot d'or | œil de l'Ender | lingot d'or |
  | dalle carmin | dalle carmin | dalle carmin |

- **Utiliser**
  - Clic droit avec un livre « Here we go » ou « Here we come » : le livre se pose sur le socle (l'ancien tombe). Clic droit main vide : le livre ressort.
  - Un **joueur** qui marche sur une plateforme garnie d'un livre « Here we go » est téléporté 0,5 s plus tard, **sur** le bloc de destination (ou le premier espace libre au-dessus), jamais dedans.
  - Arrivé sur une autre plateforme, il n'en repart pas avant d'en être descendu.
  - Le livre s'ouvre quand un joueur est à moins de 5 blocs, se referme sinon. Lumière 4, petit carillon régulier.
- **Astuces**
  - La plateforme se casse à la pioche et rend son livre.

### Livre « Here we go »

<img src="media/divers-icone-here-we-go.png" width="48">

- **Obtenir** (sans forme) : livre + perle de l'Ender + boussole.
- **Utiliser** : clic droit dans le vide ouvre l'écran des 3 modes.

  | Mode | Destination |
  |---|---|
  | Se téléporter à une position enregistrée au hasard | une des positions enregistrées, tirée au hasard. En main, clic droit sur un bloc : l'ajoute (clic à nouveau : la retire). Même dimension uniquement. |
  | Se téléporter au dernier livre « Here we go » utilisé | la plateforme d'où le joueur est parti lors de sa dernière téléportation |
  | Se téléporter au mini-jeu en cours | une plateforme à livre « Here we come » du mini-jeu tiré par la partie la plus proche (plateformes listées sur sa [[page de mini-jeu|Deroulement-d-une-partie]]). Le joueur prend une place de son groupe qui reste libre, priorité la plus haute d'abord, puis la condition la plus précise, puis la place la moins remplie ; il retrouve la même place s'il revient. Sinon, un message dit pourquoi : aucun mini-jeu en cours, mini-jeu pas encore choisi, aucun livre « Here we come », plus de place. |

- **Astuces**
  - Un livre neuf est en mode « mini-jeu ».
  - On atterrit au-dessus du bloc cliqué : viser le sol d'arrivée.

### Livre « Here we come »

<img src="media/divers-icone-here-we-come.png" width="48">

- **Obtenir** (sans forme) : livre + perle de l'Ender + laisse.
- **Utiliser** : clic droit dans le vide ouvre la liste des conditions d'arrivée (32 max) : groupe (tout le monde, joueurs, spectateurs, équipe A, équipe B), capacité (0 = illimitée) et poids de priorité. Sert au mode « mini-jeu » du livre « Here we go » : à poser sur les plateformes d'arrivée d'un mini-jeu.
- Une condition d'équipe passe avant « joueurs » / « spectateurs », qui passent avant « tout le monde ».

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

- **Obtenir** : un piston qui pousse **vers le bas** sur un villageois adulte (piston posé juste au-dessus de sa tête, pieds du villageois 2 blocs sous le piston, sur une case d'air) le transforme en bloc. Le bloc se récupère en le cassant (instantané).
- **Utiliser**
  - Tombe comme du sable. Sons de villageois. Parle au joueur le plus proche (10 blocs) : posé, cassé, sous l'eau, en feu, en hauteur, entouré d'herbe ou de pierre.
  - Tomber dessus d'au moins **10 blocs** (+2 blocs par point de dureté du bloc plein en dessous : pierre 13, obsidienne 110) casse les deux blocs et révèle un [[Marchand caché|Marchand-cache]]. Pas en aventure ni en spectateur.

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
  - Clic droit sur un bloc à cartouches (case, Looting Box…) : ouvre son inventaire.
  - Relie une case à ses destinations : clic sur la case, puis clic sur chaque destination ; nouveau clic sur la case : délie.
  - Démonte tout bloc en plastique d'un coup ([[Plastique|Plastique]]).

## Boule de cristal en grenat

<img src="media/divers-icone-boule-grenat.png" width="48">

- **Obtenir** : 1 boule.

  | | | |
  |---|---|---|
  | | bloc de redstone | |
  | bloc de redstone | étoile du Nether | bloc de redstone |
  | | bloc de redstone | |

- **Utiliser** : seul usage, la baguette de jetons (boule / bloc d'or / bâton de blaze, en colonne). Voir [[Pions|Pions]].

## Enchantement Maître du jeu (Game Master)

<img src="media/divers-icone-baguette.png" width="48">

- **Obtenir** : trésor, jamais à la table d'enchantement ni chez les bibliothécaires. Livre enchanté trouvé :

  | Source | Chance |
  |---|---|
  | coffre de manoir | 25 % |
  | évocateur tué par un joueur | 5 % |
  | illusionniste tué par un joueur | 25 % |

- **Utiliser** : à l'enclume, sur la **baguette de jetons** uniquement (niveau 1). La baguette permet alors :
  - de régler la taille du pion d'un autre joueur ;
  - `/steveparty exclude <pion>` sur n'importe quel pion d'une partie à moins de 100 blocs, sans y participer.

## Catalogue de mini-jeux

<img src="media/divers-icone-catalogue.png" width="48"> <img src="media/divers-icone-page-mini-jeu.png" width="48">

- **Obtenir** : sans forme, livre et plume + carte + horloge + disque « otherside ».
- **Utiliser** : clic droit dans le vide : 91 emplacements pour les pages de mini-jeux. À poser dans le contrôleur de fête : voir [[Déroulement d'une partie|Deroulement-d-une-partie]].
