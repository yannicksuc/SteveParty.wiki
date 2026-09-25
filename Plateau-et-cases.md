# Plateau et cases

Le plateau se construit avec des cases ; chaque case reçoit des **cartouches** qui lui donnent un rôle et ses destinations.

<img src="media/plateau-vue-ensemble.jpg" width="660">

| Bloc / objet | Rôle | Emplacements |
|---|---|---|
| Case (Tile) | case normale, compte comme un pas | 16 cartouches |
| Tuile simple (Simple Tile) | case à un seul rôle, compte comme un pas | 1 cartouche |
| Point de déclenchement (Check Point) | point de passage, **ne compte pas** comme un pas | 16 cartouches |
| Routeur redstone de cases | pilote la redstone d'autres cases | 1 cartouche |
| Clé (Wrench) | relie les cases entre elles sur place | — |

## Cases

**Case**
- **Obtenir** : 1 case.

  | | | |
  |---|---|---|
  | tapis | tapis | tapis |
  | plaque de pression légère | coffre | plaque de pression légère |

  (tapis = n'importe quelle couleur)
- **Utiliser** : se pose dans 8 directions (pas de 45°, selon le regard). Hauteur 2 px.

**Tuile simple**
- **Obtenir** : 1 tuile.

  | | | |
  |---|---|---|
  | tapis | tapis | tapis |
  | | plaque de pression légère | |

  (tapis = n'importe quelle couleur)
- **Utiliser** : comme la Case, mais une seule cartouche (la redstone n'a donc aucun effet sur elle).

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

- Chaque Case ou Tuile simple atteinte = 1 pas ; un Point de déclenchement = 0 pas.
- Bifurcation : des flèches apparaissent pour le propriétaire du pion (sinon le joueur le plus proche) ; clic droit **main vide** sur une flèche pour choisir.
- Destination à plus de 50 blocs : le pion s'y téléporte.
- Fin des pas sur une case : son rôle s'active (son + effet de la cartouche). Détails : [[Pions|Pions]].
