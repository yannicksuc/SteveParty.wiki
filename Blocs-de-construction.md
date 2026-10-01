# Blocs de construction

Terre cuite polie et béton poli, en blocs lisses et en briques biseautées, avec escaliers, dalles et murets : 264 blocs de décor.

## Les deux familles

<img src="media/construction-palette.png" width="660">

*De haut en bas : terre cuite polie, ses briques, béton poli, ses briques.*

| Famille | Couleurs | Blocs par couleur | Dureté (bloc / briques) | Outil |
|---|---|---|---|---|
| Terre cuite polie | 17 : la terre cuite simple + les 16 teintes | 8 | 1,25 / 1,5 | pioche requise |
| Béton poli | 16 teintes | 8 | 1,8 / 2,0 | pioche requise |

Les 8 blocs d'une couleur : bloc, briques, escalier, dalle, muret, escalier en briques, dalle en briques, muret en briques.
Noms en jeu : « Terre cuite polie blanche », « Briques de béton poli rouge », « Muret en briques de terre cuite polie »…

<img src="media/construction-terre-cuite-blocs.jpg" width="320"> <img src="media/construction-beton-blocs.jpg" width="320">

## Briques biseautées

<img src="media/construction-briques-gros-plan.jpg" width="480">

- Joints plus sombres en biseau (arête haut-gauche éclairée, bas-droite dans l'ombre) : chaque brique se lit nettement.
- Chaque brique a sa propre nuance (±9 %). Chaque zone de 8×8 blocs tire au hasard une texture parmi 4, d'après sa position : un grand mur ne se répète jamais et les zones se raccordent sans couture.
- Vaut pour les briques, leurs escaliers, dalles, murets et leurs objets en main. Aucun coût de rendu en plus (géométrie vanilla).

## Carrelage

**Carrelage en béton poli** et **Carrelage en terre cuite polie** : blocs décoratifs dont chaque face montre un damier de 2×2 petits carreaux polis en deux couleurs.

<img src="media/construction-recettes-carrelage.png" width="816" alt="Bleu et blanc en damier : 4 carrelages ; damier inversé ; tailleur de pierre : carrelage d'une seule couleur">

*Damier A/B → 4 carrelages · damier inversé → le damier décalé · tailleur de pierre → une seule couleur.*

- **Obtenir** : dans une grille 2×2, deux blocs polis de couleurs différentes en damier (A en haut à gauche et en bas à droite, B en haut à droite et en bas à gauche) → **4 carrelages**.
- La couleur placée en haut à gauche est celle du carreau en haut à gauche de chaque face : inverser A et B donne le damier décalé.
- Toutes les paires de couleurs sont possibles (16 pour le béton ; 17 pour la terre cuite, avec la terre cuite naturelle), sans mélanger béton et terre cuite.
- **Une seule couleur** : au tailleur de pierre, à partir du bloc poli (1 → 1).
- Le damier se prolonge d'un bloc à l'autre, y compris dans les angles.
- L'objet indique ses couleurs dans son nom (« Carrelage en béton poli (bleu et blanc) ») et les conserve quand on le pose, le mine (à la pioche) ou le sélectionne en créatif.

## Obtenir

**Établi** (exemple en blanc, même schéma pour chaque couleur) :

| Recette | Grille | Résultat |
|---|---|---|
| Bloc poli | 2×2 terre cuite blanche (ou béton blanc) | 4 |
| Briques | 2×2 bloc poli | 4 |
| Escalier | 6 en escalier (`#  ` / `## ` / `###`) | 4 |
| Dalle | 3 en ligne | 6 |
| Muret | 2 lignes de 3 | 6 |

Escaliers, dalles et murets en briques : même recette avec les briques.

**Tailleur de pierre** (1 bloc en entrée) :

| Entrée | Sorties |
|---|---|
| Terre cuite / béton vanilla | bloc poli, briques, escalier, muret, briques en escalier, briques en muret (×1) · dalle, dalle en briques (×2) |
| Bloc poli | briques et toutes les formes (dalles ×2) |
| Briques | escalier, muret (×1) · dalle (×2) en briques |

## Astuces
- Le tailleur saute l'étape du bloc poli : terre cuite vanilla → escalier en briques directement.
- La terre cuite polie garde la couleur de carte et le son de note (grosse caisse) de la terre cuite vanilla.
- Chaque recette apparaît dans le livre de recettes dès qu'on ramasse son ingrédient ; avec REI, un clic sur un bloc montre toute la chaîne.
