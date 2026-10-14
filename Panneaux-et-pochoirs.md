# Panneaux et pochoirs

Découpe un motif 16x16 dans un pochoir, puis peins-le ou grave-le sur des panneaux, des murs, le sol ou le plafond.

<img src="media/panneaux-types.jpg" width="800" alt="Les 5 panneaux côte à côte dans une prairie">

*Chevalet, Grand panneau en bois, Panneau en bois découpé, Pierre gravée, Panneau routier en plastique.*

| Objet / bloc | Rôle |
|---|---|
| Pochoir (Stencil) | Porte un motif 16x16 |
| Fabrique de pochoirs (Stencil Maker) | Dessine le motif, garde ta bibliothèque |
| Marteau à pochoirs (Stencil Hammer) | 9 pochoirs + 9 teintures, tamponne d'un coup de marteau |
| Chevalet, Grand panneau en bois, Panneau en bois découpé, Pierre gravée, Panneau routier en plastique | Les panneaux qui reçoivent un symbole |

---

## Pochoir

<img src="media/panneaux-icone-pochoir.png" width="64">

- **Obtenir**
  - Craft (donne **2** pochoirs vierges) :
    ```
     N       N = pépite de fer
    NPN      P = papier
     N
    ```
  - **Copie** : 1 pochoir découpé + 1 à 8 pochoirs vierges, n'importe où dans la grille → autant de copies **+ 1** (l'original revient).
  - **Coffres de structures** : 1 ou 2 pochoirs à motif, dans presque tous les coffres de structures (tableau ci-dessous). Toujours un motif à débloquer ; une fois sur deux, un motif que celui qui ouvre le coffre n'a pas encore.
- **Utiliser** : pochoir dans une main, teinture dans l'autre, clic droit sur un panneau ou une face de bloc (voir [Peindre](#peindre)). Le pochoir n'est **jamais consommé**.
- **Astuces**
  - L'icône du pochoir montre son motif ; l'info-bulle donne son nom (ou « Motif personnalisé »).
  - Un pochoir vierge ne peint ni ne grave rien.

<details><summary>Chance de trouver des pochoirs, par coffre</summary>

| Coffre | Chance |
|---|---|
| Cartographe de village, trésor de bastion, trésor de cité de l'End | 50 % |
| Igloo, bibliothèque de fort, récompense sinistre des chambres des épreuves | 40 % |
| Tailleur de pierre, pyramide du désert, temple de la jungle, épave (cartes) | 35 % |
| Berger, temple de village, donjon, puits de mine, avant-poste, manoir, cité antique, trésor enfoui, grande ruine sous-marine, récompense des chambres des épreuves, forteresse du Nether | 30 % |
| Maisons de village (plaines, désert, savane, neige, taïga), tanneur, épave (provisions, trésor), chambres des épreuves (provisions, couloir, intersection), pont et écurie de bastion | 25 % |
| Forgerons, armurier, boucher, archer, pêcheur, couloir et croisement de fort, portail en ruine, petite ruine sous-marine, entrée et tonneau d'intersection des chambres des épreuves, autres coffres de bastion | 20 % |
| Glacière de cité antique | 15 % |

Coffres générés seulement ; une table remplacée par un datapack n'est pas modifiée.
</details>

---

## Fabrique de pochoirs

<img src="media/panneaux-editeur.jpg" width="560" alt="L'éditeur de la Fabrique de pochoirs en survie : bibliothèque avec les motifs offerts et des cases à cadenas, grille, outils en icônes">

- **Obtenir** (se mine à la pioche) :
  ```
  i_i      i = lingot de fer
   I       _ = dalle de pierre lisse
           I = bloc de fer
  ```
- **Utiliser**
  - Clic droit avec un pochoir → **un seul** pochoir entre (le reste de la pile reste en main). Le motif s'affiche sur le bloc.
  - Clic droit → ouvre l'éditeur. Accroupi + clic droit → reprend le pochoir.
  - Casser la fabrique fait tomber le pochoir.
- **Éditeur**
  - Grille 16x16 : **clic gauche = découper** un pixel, **clic droit = boucher**, glisser trace une ligne. Derrière le pochoir, le dessus clair de la fabrique : les pixels découpés ressortent sur le métal.
  - Outils en icônes (leur nom dans l'info-bulle) : Tout boucher, Tout découper, Inverser, Retourner, Renverser, Pivoter ; Annuler / Rétablir (Ctrl+Z, Ctrl+Y ou Ctrl+Maj+Z, 64 étapes, grisés quand il n'y a rien à annuler) ; Enregistrer / Oublier (corbeille), **favori** (étoile : ajoute le motif en cours aux favoris de la bibliothèque, ou l'en retire), Retirer.
  - Le motif est enregistré sur le pochoir avec « Sauver » (le bouton vert) et à la fermeture.
- **Bibliothèque** (à gauche de l'éditeur)
  - Personnelle, gardée à la mort, **128 motifs** max.
  - Se remplit toute seule : chaque pochoir à motif porté dans l'inventaire est appris (vérifié toutes les 2 s). « Enregistrer » ajoute le motif de la grille, « Oublier » le retire.
  - Clic gauche sur un motif → le copie dans la grille (gratuit). Clic droit → **favori** (cadre doré, listé en premier).
  - Puis les **50 motifs intégrés**. En survie, seuls les **flèches haut, droite, bas, gauche, la croix et la coche** sont offerts dès le départ ; les autres apparaissent en **cases à cadenas** (« Verrouillé : trouve ce pochoir dans les coffres du monde ») jusqu'à ce qu'un pochoir découpé à ce motif passe dans ton inventaire (trouvé dans un coffre, donné par un ami…). Un motif débloqué le reste, même oublié de la bibliothèque. En créatif, tous sont listés.
  - Tout débloquer accorde le défi **« Collectionneur de pochoirs »**.
- **Astuces**
  - Un motif trouvé une fois se recopie à volonté sur n'importe quel pochoir vierge, sans craft de copie.
  - Molette pour faire défiler une longue bibliothèque.

<img src="media/panneaux-motifs-bibliotheque.png" width="640" alt="Les 50 motifs intégrés par catégorie, les 6 offerts encadrés d'or">

*Les 50 motifs intégrés (blanc = découpé) ; cadre doré : offert dès le départ en survie.*

---

## Peindre

<img src="media/panneaux-peindre.jpg" width="100%" alt="Le même chevalet gravé, peint en bleu, repeint en rouge">

*Pochoir seul (gravé) → pochoir + teinture bleue → teinture rouge seule (repeint).*

Un item dans chaque main, peu importe laquelle. Clic droit sur le panneau :

| En main | Effet | Consommé |
|---|---|---|
| Pochoir + teinture | Peint le motif dans cette couleur | 1 teinture |
| Pochoir seul | Grave le motif, sans peinture | rien |
| Teinture seule | Repeint le symbole déjà là (et le ravive s'il était pâli) | 1 teinture |
| Poche d'encre luisante | La peinture brille la nuit (symbole **peint** seulement) | 1 poche |
| Éponge | La peinture ne brille plus | rien |
| Éponge mouillée | Efface tout le symbole | rien |
| Pinceau, maintenu | Pâlit le symbole d'un cran toutes les 0,5 s ; au 5e coup il disparaît | 1 usure par coup |
| Marteau à pochoirs | Peint (ou grave) sa sélection | 1 teinture (rien si « Graver ») |

Rien n'est consommé si rien ne change (même motif, même couleur) ni en créatif.

### Sur un mur, le sol ou le plafond

- Pochoir + teinture (ou le marteau) sur la **face pleine** de n'importe quel bloc → **Peinture au pochoir** : une couche fine devant la face. 1 teinture.
- Il faut de la peinture : un mur ne se grave pas.
- Le symbole est à l'endroit pour toi : droit sur un mur, tourné selon ton regard au sol et au plafond.
- Se retouche comme un panneau (teinture, encre luisante, éponge). Pinceau ou éponge mouillée → elle disparaît.
- **Incassable en frappant** en survie et en aventure, quel que soit l'objet (outils compris) ; seul un joueur en créatif peut la casser.
- Ne donne rien quand elle part. Elle part aussi si l'eau coule dessus, si un piston la pousse, ou si son bloc est cassé. On peut poser un bloc par-dessus.

---

## Marteau à pochoirs

<img src="media/panneaux-icone-marteau-a-pochoirs.png" width="96" alt="Marteau à pochoirs"> <img src="media/panneaux-recette-marteau.png" width="336" alt="Recette : cuir, planches, cuir / pochoir / bâton">

- **Apparence** : un marteau-tambour en bois, fût cerclé de deux bandes de métal, avec une **fenêtre de niveau de peinture** sur le côté. Cette jauge prend la couleur de la teinture choisie ; sans teinture (ou en « Graver »), c'est du verre vide. Ses peaux de tambour jaune pastel montrent le pochoir choisi dans la couleur choisie (empreinte sombre et translucide si « Graver », rien s'il est vide).
- **Obtenir** (ne s'empile pas), recette débloquée avec du cuir ou un pochoir :
  ```
  LPL      L = cuir, P = planches (toute essence)
   S       S = pochoir (n'importe lequel)
   K       K = bâton
  ```
- **Utiliser**
  - **Clic droit : frapper pour tamponner** (accroupi ou non). Le marteau s'élance puis frappe la surface visée : bruit sourd de tambour en bois, éclaboussure de peinture de la couleur choisie, le motif s'imprime en partant du point d'impact (« Graver » projette des miettes). Mêmes cibles que pochoir + teinture (panneau ou face de bloc), 1 teinture de la pile choisie par coup, un coup toutes les **0,45 s**. Sur un Panneau en bois découpé, « Graver » le découpe selon le pochoir.
  - **Clic gauche : sa roue.** D'un côté les teintures chargées (avec leur nombre), de l'autre les pochoirs (leur nom au survol), en haut **Ajouter des munitions** : son inventaire, 1re ligne = 9 pochoirs, 2e ligne = 9 piles de teintures. Un choix s'applique aussitôt ; recliquer la couleur déjà choisie passe en **Graver** (pas de peinture : sur un panneau, le motif est gravé).

  <img src="media/panneaux-roue-marteau.jpg" width="420" alt="Roue du marteau : teintures à gauche, pochoirs à droite, Ajouter des munitions en haut">
  - **HUD** juste au-dessus de la barre d'objets (au-dessus des cœurs en survie), à la place du nom de l'objet, caché pendant ce temps : le pochoir dans sa couleur et la peinture (une pioche en netherite pour « Graver », une hache devant un panneau découpé), sous le rappel des commandes en transparence. Même disposition que celui du [[Pinceau lieur|Plateau-et-cases]].

  <img src="media/panneaux-hud-marteau.jpg" width="440" alt="HUD du marteau : pochoir étoile, teinture jaune ×32, rappel des commandes">
- **Astuces**
  - L'info-bulle dit combien de teintures restent.
  - Vide, il le dit : clic gauche, puis Ajouter des munitions en haut de la roue.
  - Marteau brûlé dans la lave ou détruit au sol : son contenu tombe, comme un sac.
  - « Graver » ne marche pas sur un mur (il faut une couleur).

---

## Les panneaux

Tous : **16 orientations** comme un panneau vanilla, peuvent être immergés, et **gardent leur symbole** (motif, couleur, lueur) et leur matériau une fois cassés. Clic molette = même panneau vierge du même matériau ; Ctrl + clic molette (créatif) = avec son symbole.

Les recettes à matériau exigent **le même bloc** partout (pas de panneau moitié chêne, moitié bouleau). Le matériau donne le nom : « Chevalet (Planches de bouleau) ».

| Panneau | Recette → quantité | Se pose | Particularité |
|---|---|---|---|
| Chevalet | `PPP` `PPP` `S S` (planches, bâtons) → 2 | Au sol | Toutes planches, mods compris |
| Grand panneau en bois | 9 planches → 2 | Sur poteau, suspendu, à plat | Planche 24x18, symbole au centre |
| Panneau en bois découpé | ` P ` `PPP` ` P ` → 2 | Sur poteau, suspendu, à plat | Se découpe à la hache |
| Pierre gravée | ` R ` `RRR` (roche) → 1 | Au sol ou sur poteau | Vraie gravure, linteau, pioche |
| Panneau routier en plastique | bloc de plastique au-dessus de granulés de plastique → 2 | Sur poteau, suspendu, à plat | 6 plaques, flotte |

### Chevalet (Easel Sign)

- **Obtenir** : `PPP` / `PPP` / `S S`, P = planches (toute essence, mods compris), S = bâton → 2.
- **Utiliser** : se pose sur un bloc solide. Contre le côté d'une barrière ou d'un muret, il se pose au sol, dos contre elle.
- **Identifiants** : `steveparty:easel_sign` et `steveparty:<bois>_easel_sign`.

### Grand panneau en bois

- **Obtenir** : 9 planches identiques → 2.
- **Utiliser** : voir [Poser un panneau](#poser-un-panneau). Le poteau reste droit, seule la planche tourne.

### Panneau en bois découpé

- **Obtenir** : ` P ` / `PPP` / ` P `, planches identiques → 2.
- **Utiliser**
  - Non découpé : un carré plein.
  - **Pochoir + hache** (une dans chaque main), clic droit → la planche est découpée suivant le motif (1 pixel de bois par pixel découpé). 1 usure de hache.
  - Éponge mouillée → rend la planche entière.
- **Astuces** : ni teinture, ni encre, ni pinceau dessus : c'est la silhouette qui compte.

### Pierre gravée

- **Obtenir** : ` R ` / `RRR`, R = même roche → 1. Roches : pierre, granite, diorite, andésite, tuf, ardoise des abîmes, pierres taillées, pierre lisse, calcite, bloc de spéléothème, grès (et rouge, et lisses), netherrack, basalte, pierre noire, pierre de l'End, obsidienne, et les pierres des mods (tags `c:stones`, `c:cobblestones`, `c:sandstone_blocks`).
- **Utiliser**
  - Pioche requise. Se pose sur un bloc à dessus plein, ou sur une barrière / un muret.
  - Le pochoir **creuse** vraiment le motif ; une teinture peint la gravure.
- **Astuces**
  - Pierres côte à côte, tournées dans le même sens (un des 4 côtés) : leurs sommets se soudent en **un seul linteau**.
  - Un ou deux cailloux au pied, selon l'emplacement.

### Panneau routier en plastique

- **Obtenir** : un [[bloc de plastique|Plastique]] au-dessus de granulés de plastique → 2. La couleur du bloc = couleur de la plaque (16 couleurs).
- **Utiliser**
  - **[[Clé à molette|Objets-divers]]** (main principale), clic droit → plaque suivante : ronde → carrée → losange → triangle → étoile → cœur.
  - Se peint comme les autres.
- **Astuces**
  - Pas sur un poteau (au sol, au mur, au plafond) : il **flotte** comme le [[plastique|Plastique]]. Sous l'eau il remonte et se couche à la surface, s'aplatit sous un bloc qui l'arrête, se couche sur le magma qui l'attire vers le bas. Une chaîne le retient.
  - Pas besoin de support dans ce cas : il ne tombe pas.

---

## Poser un panneau

Grand panneau en bois, Panneau en bois découpé et Panneau routier en plastique :

| Clic droit sur… | Résultat |
|---|---|
| Le dessus d'une barrière ou d'un muret, **accroupi** | Debout sur le poteau, 16 orientations |
| Le côté d'une barrière ou d'un muret | Suspendu au poteau, tourné vers toi |
| Toute autre face assez pleine (mur, sol, plafond, et dessus d'un poteau sans s'accroupir) | À plat contre elle ; au sol, le haut du symbole part loin de toi |

- Poteau = toute barrière ou tout muret (mods compris, barrières en plastique aussi).
- Le panneau tombe si son support part (sauf le plastique qui flotte).
- Chevalet et Pierre gravée, eux, se posent seulement debout, au sol.

---

## Ce qui est consommé

| Action | Coût |
|---|---|
| Peindre (pochoir, marteau, panneau ou mur) | 1 teinture |
| Graver, changer de plaque, éponge, éponge mouillée | rien |
| Encre luisante | 1 poche |
| Pinceau | 1 usure par coup (5 coups pour effacer) |
| Découpe | 1 usure de hache |
| Pochoir | jamais consommé (sauf dans le craft du marteau) |

Rien n'est dépensé si le résultat est identique, ni en créatif.
