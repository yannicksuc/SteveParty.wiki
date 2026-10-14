# Tuyaux

Des tuyaux de voyage : on entre par une embouchure et on ressort par une autre.

## Obtenir

<img src="media/plastique-recettes-tuyaux.png" width="684" alt="Recettes : tuyau (6 blocs de plastique), tuyau à hublot (4 plastique + 2 verre), tuyau en verre (6 verre), tuyau en verre teinté (6 verre teinté)">

| Tuyau | Recette → 6 | Aspect |
|---|---|---|
| **Tuyau** (16 couleurs) | `P P` / `P P` / `P P` : 6 blocs de [[plastique|Plastique]] d'une couleur | opaque |
| **Tuyau à hublot** (16 couleurs) | `P P` / `V V` / `P P` : 4 blocs de plastique + 2 verre | plastique le long des arêtes, vitre continue d'un bloc à l'autre |
| **Tuyau en verre** | `V V` / `V V` / `V V` : 6 blocs de verre | en verre |
| **Tuyau en verre teinté** (16 couleurs) | 6 blocs de verre teinté d'une couleur, même forme | en verre teinté |

## Poser

- Posé **contre** un tuyau ou **devant son embouchure**, un tuyau s'y raccorde, quels que soient la sorte et la couleur ; posé simplement à côté, non.
- Posé contre un bloc solide, il s'y **fixe** (un seul bloc solide par tuyau ; la [[Clé à molette|Plateau-et-cases]] change lequel, jusqu'à « aucun »).
- Le bout de chaque tuyau devient une **embouchure**. S'il rentre dans son bloc solide, c'est un **bout bouché** : une téléportation.

## Voyager

- **Entrer** par une embouchure : clic droit dessus, s'accroupir devant elle (ou dedans), ou y tomber ou voler assez vite, sans dégâts. Les créatures, les [[pions|Pions]] et les objets y entrent en tombant dedans. Une chute d'au moins **3 blocs** sur une embouchure y fait toujours entrer. S'accroupir ne fait pas entrer avec une Page de mini-jeu ou une Clé à molette en main.
- **Fermer** une embouchure : un bloc dont la face contre elle est pleine (bloc plein, piston ou sa tête poussée contre elle, dalle posée sur une embouchure vers le haut) la ferme : rien n'y entre. Une barrière ou une torche la laisse ouverte.
- Le voyageur file dans le tuyau (qui gonfle sur son passage) et **ressort**, à la même vitesse, par une autre extrémité du réseau choisie au hasard.
- **À l'intérieur**, le voyageur est dessiné aussi grand que le tube, nage dans les tuyaux horizontaux, se tient droit dans les verticaux et se plie dans les coudes ; la vue suit le tuyau en douceur, la souris reste libre. À la troisième personne (F5), la caméra garde sa distance normale et on voit son personnage dans le tuyau. Il file tête la première (les animaux museau en avant), s'étire avec la vitesse, s'écrase dans les coudes et rebondit en sortant.
- **En sortant**, joueurs, créatures et objets sont projetés tout droit dans l'axe de l'embouchure (bien au-dessus d'une embouchure vers le haut) et retombent dessus sans être réaspirés ; l'embouchure se rouvre pour eux dès qu'ils ont posé le pied ailleurs (un joueur posé dessus peut aussi se ré-accroupir ou cliquer). Retomber sur l'embouchure d'un autre tuyau y fait entrer aussitôt.
- **Bout bouché** : un tuyau qui rentre dans un bloc téléporte vers l'embouchure la plus proche **de la couleur de ce bout bouché** (le dernier bloc atteint, peu importe la couleur de l'embouchure par laquelle on est entré), à moins de **100 blocs**, dans la même dimension ; s'il n'y en a pas, on revient par où on est entré.
- Le plastique opaque et à hublot d'une même couleur comptent comme une seule couleur ; le verre et chaque verre teinté comme la leur.
- Les longs trajets n'existent que par les tuyaux des mini-jeux : pendant une partie, ou par un [Tuyau de mini-jeu](#tuyaux-de-mini-jeu).

## Tuyaux de mini-jeu

Liés à une Page de mini-jeu, les tuyaux de couleur font sortir et rentrer les joueurs d'un mini-jeu ; leur couleur donne leur rôle (Joueurs, équipes, Spectateurs, Entrée, Sortie). Voir [[Déroulement d'une partie|Deroulement-d-une-partie]].

Un **Tuyau de mini-jeu** est l'entrée du mini-jeu **hors partie**. Il en existe trois, selon leur portée :

| Tuyau | Obtenir (→ 1) | Portée |
|---|---|---|
| **Tuyau de mini-jeu en cuivre** | `C C` / `CPC` / `C C` : 6 lingots de cuivre autour d'une feuille de papier | 100 blocs |
| **Tuyau de mini-jeu en fer** | `FSF` / `FTF` / `F F` : 6 lingots de fer, 1 [Party Star](Etoiles) en haut, le tuyau en cuivre au centre | toute sa dimension |
| **Tuyau de mini-jeu en or** | `OEO` / `STS` / `O O` : 4 lingots d'or, 1 œil de l'Ender en haut, 2 Party Stars sur les côtés, le tuyau en fer au centre | toutes les dimensions |

- C'est un tuyau comme les autres sur lequel on **imprime une Page de mini-jeu** : clic dessus avec la page, elle apparaît dans son encoche et **reste dans la main** (rien à récupérer). Main vide sur l'encoche (ou accroupi) : la page s'efface. Cassé, le tuyau **garde sa page** et la remontre une fois reposé. Délier le tuyau dans l'éditeur de la page (onglet « Tuyaux ») efface aussi la page. Sans page, il se comporte comme un tuyau ordinaire.
- Liez-lui des tuyaux de couleur : qui entre par une embouchure…

  | Embouchure | Ressort par un tuyau |
  |---|---|
  | verte | Joueurs |
  | bleue | Équipe A |
  | rouge | Équipe B |
  | violette | Équipe C |
  | orange | Équipe D |
  | blanche ou en verre | Spectateurs |
- Qui entre directement dans le tuyau de mini-jeu, ou par une couleur sans tuyau sur la page, arrive par les tuyaux Entrée (noirs), sinon Spectateurs, sinon Joueurs puis les équipes.
- Pendant une manche, les tuyaux liés à la page sont fermés à ses joueurs et spectateurs : la fin de la manche les ramène où ils étaient. Hors manche, un tuyau lié ramène par le dernier Tuyau de mini-jeu emprunté s'il est programmé avec cette page et à portée (cuivre 100 blocs, fer la dimension, or partout), sinon par le plus proche à portée, en sortant par l'embouchure de la même couleur ; sans Tuyau de mini-jeu à portée, c'est un tuyau ordinaire. Un joueur mort ou déconnecté pendant la manche est remis en état et ramené à sa place à son retour.
- Si le mini-jeu est hors de portée, un message indique quel tuyau il faut.
