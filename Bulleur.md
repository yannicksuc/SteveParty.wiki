# Bulleur

Le **Bulleur** (Bubbler) est une plaque bleue basse, une grille au milieu, qui souffle sans arrêt de petites bulles. Ce qui monte dessus (un joueur, un mob, un objet lâché) est enfermé dans une **bulle de savon** qui s'élève, puis flotte en attendant qu'on la pilote.

## Obtenir

1 Bulleur ; le seau d'eau est rendu vide.

| | | |
|---|---|---|
| | redstone | |
| [granulés de plastique](Plastique) | seau d'eau | granulés de plastique |
| granulés de plastique | granulés de plastique | granulés de plastique |

Le Bulleur sert aussi à fabriquer la [Bulle d'apparition](Plateau-et-cases#bulle-dapparition) : Bulleur + verre (sans forme) donnent 2 Bulles.

## La montée

- **Entrer** : marcher sur le Bulleur (ou y tomber, ou y lâcher un objet). Accroupi, un joueur passe dessus sans être pris. Les mobs trop gros (plus de 1,5 bloc de large ou 2,6 de haut) passent aussi.
- **Hauteur** : la bulle monte d'autant de blocs que le **signal de redstone** reçu par le Bulleur (1 à 15) ; sans signal, **15 blocs**. Les petites bulles du Bulleur montent exactement jusque-là : elles montrent où la bulle s'arrêtera.
- **En haut**, la bulle **flotte** sur place en se balançant doucement, jusqu'à ce que son passager décide.
- Plusieurs entités qui entrent ensemble se retrouvent dans **une seule grosse bulle**.

## Piloter

- **Propulsion** : maintenir **Saut** charge un souffle, comme la barre de saut d'un cheval ; au relâchement, un souffle d'air propulse la bulle **là où l'on regarde** (en 3D : vers le haut, le bas, les côtés). Pleine charge : une quinzaine de blocs. On peut recommencer un peu après, n'importe où, pas seulement en haut.
- **Dériver** : ZQSD (WASD) poussent la bulle aussi, mais bien plus lentement, avec de l'inertie.
- Une bulle poussée ou propulsée ne revient plus à sa hauteur : elle flotte librement, l'air la freine peu à peu.

## Sortir, éclater

- **Sortir** : frapper (touche d'attaque) depuis l'intérieur : on sort, la bulle éclate. S'accroupir fait de même.
- **Coups** : frapper une bulle de l'extérieur la **pousse** (dans le sens du coup) avec une chance sur 4 de l'éclater. Avec un outil **Toucher de soie**, elle n'éclate **jamais** : elle est seulement poussée.
- **Projectiles** : une flèche (ou tout autre projectile) l'éclate, **sauf une boule de neige**, qui la pousse dans son sens. Un distributeur qui tire des boules de neige fait un **canon à bulles**.
- **Durée** : une bulle éclate d'elle-même au bout de **30 secondes**.
- **Mini-jeux** : une bulle qui franchit la limite d'une zone de mini-jeu éclate.
- Le feu, la lave, une explosion l'éclatent aussi.
- **En éclatant**, les passagers reçoivent **Chute lente** : au moins 3 secondes, plus longtemps s'ils sont haut, assez pour atterrir sans se blesser. Un objet retombe tel quel.

## Fusion

Deux bulles **occupées** qui se touchent **fusionnent** en une bulle plus grosse qui garde tous les passagers (8 au plus). Sa taille grandit avec le nombre de passagers. Le pilotage est **partagé** : les touches de chacun comptent (moyennées : deux joueurs qui poussent en sens contraires s'annulent, un mob à bord est un poids mort), et un souffle pousse d'autant moins que la bulle est lourde.

## Bulles d'objets

Un objet lâché sur le Bulleur flotte dans une petite bulle, qui monte comme les autres. On la pousse aux coups et aux boules de neige ; en éclatant, elle laisse tomber l'objet.

## À voir

- De l'extérieur, les passagers flottent debout dans la bulle, qui ondule et se balance comme une bulle de savon ; ses bords sont irisés.
- À la première personne, un léger halo irisé borde l'écran : on est dans une bulle.
- Sons : un « bloup » à l'entrée, un souffle à la propulsion, un petit « pop » à l'éclatement, un bouillonnement discret près du Bulleur.
