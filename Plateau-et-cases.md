# Plateau et cases

Le plateau se construit avec des cases ; chaque case reçoit des **cartouches** qui lui donnent un rôle et ses destinations.

<img src="media/plateau-vue-ensemble.jpg" width="660">

| Bloc / objet | Rôle | Emplacements |
|---|---|---|
| Tuile (Tile), bord gris | case à un seul rôle, compte comme un pas | 1 cartouche |
| Tuile avancée (Advanced Tile), bord doré | case dont la redstone choisit le rôle, compte comme un pas | 16 cartouches |
| Point de déclenchement (Check Point) | point de passage, **ne compte pas** comme un pas | 16 cartouches |
| Routeur redstone de cases | pilote la redstone d'autres cases | 1 cartouche |
| Clé (Wrench) | relie les cases entre elles sur place | — |

## Cases

**Tuile avancée**
- **Obtenir** : 1 tuile avancée.

  | | | |
  |---|---|---|
  | tapis | tapis | tapis |
  | plaque de pression légère | coffre | plaque de pression légère |

  (tapis = n'importe quelle couleur)
- **Utiliser** : 16 cartouches, la puissance redstone choisit l'active (voir plus bas).

**Tuile**
- **Obtenir** : 1 tuile.

  | | | |
  |---|---|---|
  | tapis | tapis | tapis |
  | | plaque de pression légère | |

  (tapis = n'importe quelle couleur)
- **Utiliser** : comme la Tuile avancée, mais une seule cartouche (la redstone n'a donc aucun effet sur elle).

**Point de déclenchement**
- **Obtenir** : 4 points.

  | | | |
  |---|---|---|
  | éclat de prismarine | vitre bleu clair | éclat de prismarine |
  | vitre bleu clair | coffre | vitre bleu clair |
  | éclat de prismarine | vitre bleu clair | éclat de prismarine |
- **Utiliser** : petit cube de verre flottant, lumière 7, sans collision. Un pion le traverse **sans dépenser de pas** : sert à faire des virages, des bifurcations ou des détours gratuits. Son rôle n'est jamais déclenché à l'arrivée (seul « Pause » agit, voir plus bas).

**Commun à toutes les cases**
- Ouvrir l'interface : clic droit avec une cartouche ou la Clé en main (l'une ou l'autre main).
- Clic droit avec une teinture : colore la cartouche active (sans cartouche : rien).
- Casser la case rend ses cartouches.
- **Redstone** : sortie comparateur = remplissage de l'inventaire de cartouches.

<img src="media/plateau-interface-case.jpg" width="480" alt="Interface d'une case : grille de cartouches, emplacement actif">

## Poser une tuile

<img src="media/plateau-tuiles-escalier.jpg" width="400" alt="Tuiles en pente sur un escalier, un pion dessus"> <img src="media/plateau-tuiles-coins.jpg" width="420" alt="Tuiles en diagonale sur des coins intérieurs d'escalier">

- Orientation : 8 directions (pas de 45°), toujours selon votre regard au moment de la poser.
- Se pose sur presque tout :
  - dalle du bas, neige, tapis : la tuile descend sur leur surface ;
  - escalier : elle suit la pente à 45° ; les tuiles d'un escalier forment une rampe continue ;
  - coin intérieur d'escalier : elle penche en diagonale ;
  - bloc plein, dalle du haut, escalier à l'envers : à plat.
- Les pions se tiennent sur la surface de la tuile.

## Tailles

<img src="media/plateau-tuiles-tailles.jpg" width="560" alt="Tuiles grande, petite et standard, avec un pion sur une grande tuile">

| Taille | Surface |
|---|---|
| Standard | 2x2, centrée sur son bloc |
| Petite | 1x1 : l'image couvre exactement le bloc |
| Grande | exactement 2x2 blocs ; rien ne s'y pose, casser l'un de ses blocs casse la tuile |

- **Changer de taille** : la tuile **seule** dans une grille d'artisanat → standard → petite → grande → standard (sans perte). Le nom et l'info-bulle indiquent la taille.
- La grande tuile se pose sur les 2x2 blocs les plus proches du point visé, seulement s'ils sont libres ; un pion se tient en son milieu.

## Tamponner une tuile

<img src="media/plateau-tuiles-tamponnees.jpg" width="660" alt="Tuiles tamponnées : creeper vert, étoile jaune, cœur rose, rouge">

- **Utiliser** : pochoir + teinture (une dans chaque main), ou le [[Marteau à pochoirs|Panneaux-et-pochoirs]] : la tuile prend la couleur de la teinture, motif dessiné dans une teinte plus foncée. 1 teinture (rien en créatif, rien si le look ne change pas).
- **Sans cartouche** : le look reste sur la tuile.
- **Avec une cartouche** : c'est la cartouche active qui est tamponnée. Elle garde son look une fois retirée (info-bulle « ✎ Tamponnée » + le motif), et la tuile retrouve alors le sien.
- **Éponge mouillée** : efface le tampon.

## Cartouches

<img src="media/plateau-cartouches.png" width="460">

*Cartouche, Cartouche de départ, Cartouche de pause, Cartouche d'inventaire, Clé.*

| Cartouche | Obtenir | Rôle donné à la case |
|---|---|---|
| Cartouche | 2 redstone + 2 papier + 2 [granulés de plastique](Plastique) (ci-dessous) | aucun : juste des destinations |
| Cartouche de départ | Cartouche + teinture vert clair (sans forme) | case de départ d'un pion |
| Cartouche de pause | Cartouche + teinture rouge (sans forme) | arrête le pion qui passe |
| Cartouche d'inventaire | Cartouche + coffre (sans forme) | donne ou prend des objets |

Recette de la Cartouche (`RR` / `LL` / `PP`) → 1 :

<img src="media/plateau-recette-cartouche.png" width="336" alt="Recette de la Cartouche : 2 redstone, 2 papier, 2 granulés de plastique">

**Destinations (toutes les cartouches)**
- **Utiliser** : cartouche en main droite, clic droit sur un bloc = ajoute la destination ; re-clic = la retire. Tout se passe dans une seule dimension.
- L'info-bulle liste les destinations. Seules les destinations qui sont des cases servent au déplacement.
- **Astuces** : une destination = chemin tout tracé ; plusieurs = bifurcation (le joueur choisit) ; aucune = cul-de-sac, le pion s'arrête.

### Cartouche de départ

<img src="media/plateau-case-depart.jpg" width="320">

- **Utiliser** :
  - Un [[pion|Pions]] posé dessus s'y **lie** : il flotte (± 0,2 bloc), regarde le joueur le plus proche (6 blocs), la case prend la couleur du nom du pion.
  - Clic droit main vide : vous devenez propriétaire de la case et du pion lié ; re-clic = plus de propriétaire.
  - Taper le pion lié (ou le pousser) le détache ; il ne se relie pas pendant 3 s.
  - Teinture sur la case : recolore le pion lié (et la case).
- **Astuces** : le Contrôleur de fête ne prend **que** les pions liés à une case de départ (voir [[Déroulement d'une partie|Deroulement-d-une-partie]]).

### Cartouche de pause
- **Utiliser** : un pion en mouvement s'arrête sur la case, même s'il lui reste des pas. Il repart quand la case change de rôle (autre cartouche active par redstone ou routeur, ou cartouche changée).
- Marche aussi sur un Point de déclenchement.

### Cartouche d'inventaire

- **Utiliser** :
  - Main gauche, clic droit sur un coffre (tout bloc à inventaire) : le lie ; re-clic = le délie.
  - Main droite, clic droit dans le vide : configuration. 9 emplacements « fantômes » (copies, rien n'est consommé) ; la **molette** règle la quantité (1 à 1028) ; descendre sous 1 passe l'objet en **négatif**.
  - Mode de sélection : **au hasard** (défaut) · **tous** · **cycle** (un objet après l'autre, mémorisé par case).
- **Effet** quand un pion **finit** son déplacement dessus, pour le propriétaire du pion :
  - objet positif : pris dans le coffre et donné au joueur (le trop-plein tombe à ses pieds) ;
  - objet négatif : pris au joueur et mis dans le coffre (ce qui ne rentre pas reste au joueur).
- **Couleur automatique** (d'après le 1er emplacement) : positif = bleu, négatif = rouge, vide = violet.
- **Astuces** : bleu = case « bonne », rouge = « mauvaise », violet = neutre. Ces couleurs forment les équipes des mini-jeux (voir [[Déroulement d'une partie|Deroulement-d-une-partie]]).

## Choisir la cartouche active (redstone)

- **Redstone** : la puissance reçue (0 à 15) choisit l'emplacement actif : puissance 0 = emplacement 1, puissance 1 = emplacement 2… L'interface surligne l'emplacement actif.
- Le rôle, la couleur et les destinations suivent la cartouche active : une même case peut être bleue, puis rouge, puis une pause.
- **Astuces** : un comparateur ou un compteur redstone permet des cases qui changent à chaque tour.

## Routeur redstone de cases

- **Obtenir** :

  | | | |
  |---|---|---|
  | lingot d'or | torche de redstone | lingot d'or |
  | lingot d'or | coffre | lingot d'or |
  | lingot d'or | éclat d'améthyste | lingot d'or |
- **Utiliser** : mettre une cartouche dont les destinations sont les cases à piloter (clic droit avec cartouche ou Clé en main pour ouvrir).
- **Redstone** : la puissance reçue par le routeur remplace celle des cases listées. Retirer le routeur : les cases reprennent leur propre redstone.
- **Astuces** : un seul levier change tout un plateau à distance.

## Clé

- **Obtenir** :

  | | |
  |---|---|
  | redstone | lingot de fer |
  | redstone | redstone |
  | redstone | |
- **Utiliser** :
  1. Clic droit sur une case : la Clé se lie à sa cartouche active. Case vide : la cartouche est prise dans votre main gauche.
  2. Clic droit sur d'autres blocs : ajoute / retire des destinations **directement** dans la case ; des flèches les montrent.
  3. Re-clic sur la case liée : délie la Clé.
- Casse en un coup tout bloc en [[plastique|Plastique]].
- **Astuces** : plus rapide que de sortir la cartouche de la case pour la modifier.

## Déplacement sur le plateau

<img src="media/plateau-bifurcation.jpg" width="320"> <img src="media/pions-sur-les-cases.jpg" width="320">

- Chaque Tuile ou Tuile avancée atteinte = 1 pas ; un Point de déclenchement = 0 pas.
- Bifurcation : des flèches apparaissent pour le propriétaire du pion (sinon le joueur le plus proche) ; clic droit **main vide** sur une flèche pour choisir.
- Destination à plus de 50 blocs : le pion s'y téléporte.
- Fin des pas sur une case : son rôle s'active (son + effet de la cartouche). Détails : [[Pions|Pions]].
