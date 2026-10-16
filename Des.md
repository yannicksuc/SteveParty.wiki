# Dés

On lance un dé sur une créature ou un joueur : il flotte au-dessus de sa tête, tourne, s'arrête sur une valeur et fait avancer le [[pion|Pions]] de son propriétaire.

<img src="media/des-lancer-sequence.jpg" width="100%" alt="Le dé visé sur un cochon, qui tourne au-dessus de lui, puis arrêté avec le résultat dans le chat">

*Viser → le dé tourne → résultat dans le chat.*

## Les dés

<img src="media/des-icones.png" width="336" alt="Dé simple, dé double, dé triple">

| Dé | Nombre de dés lancés | Valeurs |
|---|---|---|
| **Dé en bois** | 1 | 1 à 6, uniforme |
| **Dé simple** | 1 | 1 à 10, uniforme |
| **Dé double** | 2, liés | somme des 2 (2 à 20) |
| **Dé triple** | 3, liés | somme des 3 (3 à 30) |
| **Dé forgé** | 1 | ses propres faces, voir [Forge à dés](Forge-a-des) |

Empilables par 64. Onglet créatif **Steve Party : plateau**.

Dans la main, l'inventaire, un cadre ou au sol, les dés roulent sur eux-mêmes : toutes les secondes environ, chaque dé fait un quart de tour et montre d'autres faces, prises parmi **ses** faces (1 à 10 pour un Dé simple, 1 à 6 pour un Dé en bois, les faces gravées pour un dé forgé, avec leurs couleurs : maudites violettes, Pièces, Dette, Échange...). Le Double et le Triple montrent leurs 2 ou 3 dés, légèrement décalés.

## Obtenir

<p>
<img src="media/des-recette-de-double.png" width="336" alt="2 dés : 1 dé double">
<img src="media/des-recette-de-triple.png" width="336" alt="3 dés : 1 dé triple">
</p>

| Résultat | Recette |
|---|---|
| 1 Dé en bois | 4 **planches** (tout bois) autour d'un **charbon** ou d'un **charbon de bois** |
| 1 Dé double | 2 Dés simples (sans forme) |
| 1 Dé triple | 3 Dés simples, ou 1 Dé double + 1 Dé simple (sans forme) |
| 2 Dés simples | 1 Dé double (sans forme) |
| 3 Dés simples | 1 Dé triple (sans forme) |

Recette du Dé en bois :

| | | |
|---|---|---|
| | planches | |
| planches | charbon | planches |
| | planches | |

**Dé en bois.** Le premier dé : il se lance partout comme un Dé simple (ordre de jeu, tours, jeu libre), mais ne fait que **1 à 6**. Il ne prend ni faces gravées ni [modules](#modules-de-dé), et ne sert pas à fabriquer un Dé double ou triple. On en trouve aussi, peu souvent, dans les **coffres des villages** (maisons, cartographe, temple, quelques ateliers).

**Dé simple.** Pas de recette à l'établi : il sort de la [Forge à dés](Forge-a-des), ou d'un Dé double ou triple défait.

**Double et Triple dé.** Fabriqués avec des dés portant des [modules](#modules-de-dé), ils les conservent tous (pour un module cumulable, la plus grande quantité). Des **dés forgés** ne se combinent que s'ils portent exactement les mêmes faces ; chaque dé du Double ou du Triple lance alors ces faces. Les nombres s'additionnent, les pièces aussi, et il n'y a qu'un seul échange.

## Lancer

- **Clic droit** : le dé part devant vous et vise **votre pion**.
  - **En partie** : celui dont c'est le tour, ou qui n'a pas encore lancé pour l'ordre de jeu ; **accroupi**, ou si votre pion est introuvable ou à plus de **30 blocs**, le dé reste **au-dessus de votre tête** (jamais sur une autre créature).
  - **Hors partie** : votre pion le plus proche, à 64 blocs ; sans pion à vous, la **créature la plus proche** dans un rayon de **20 blocs**. **Accroupi** : il vise le **joueur** le plus proche.
- **Partie rapide** (réglage du Contrôleur de Party) : le dé s'arrête tout seul **5 s** après être arrivé au-dessus du pion (ou de votre tête) ; le chat l'annonce (« Partie rapide : ton dé s'arrête tout seul dans 5 s »). En partie classique, c'est vous qui l'arrêtez.
- Il se place au-dessus de la tête de sa cible et la suit tant qu'il tourne. Le lanceur en est le **propriétaire**.
- **Frapper** le dé qui tourne : il s'arrête (un dé ignore les coups de son lanceur pendant ses 10 premiers ticks). Frapper l'un des dés d'un double ou triple les arrête tous (l'un après l'autre : voir plus bas). Un dé **Lent** n'est arrêté que par son lanceur, sur la face affichée. Frapper un dé **déjà arrêté** le fait disparaître (un dé Infini revient à son lanceur) : il ne se relance pas.
- **Le suspense.** Un dé double ou triple ne s'arrête pas d'un bloc : le 1er dé tombe tout de suite sur sa face, le 2e **0,7 s** après, le 3e encore 0,7 s après, puis le **total** 0,8 s plus tard. Chaque dé qui tombe fait un petit « pop » (une note qui monte d'un dé à l'autre), le total un son plus fort. Un dé simple donne son résultat aussitôt, comme avant ; les faces choisies avec le module **Choix** aussi (pas de suspense sur un choix).
- **Le résultat se construit** à la place de la barre d'action, dans le style du HUD de partie : « LordFinn : 3 » → « 3 + 5 » → « 3 + 5 + 3 » → « = 11 », chaque valeur apparaissant quand son dé s'arrête (« ? » pour un dé qui tourne encore). Les faces spéciales gardent leur symbole et leur couleur (5★, 2☠, +3¢, −2¢, ⇄, –) ; le total s'écrit comme dans les messages de lancer (« 3, +2 pièces », « recule de 4 »...), avec ce qu'un power-up y ajoute. Le lanceur voit son nom sur une plaque dorée. Le voient : les joueurs à **20 blocs** des dés **et tous les joueurs de la partie** du lanceur, où qu'ils soient. Il reste 3,5 s après le total.
- **Double ! Triple !** Dès que deux dés montrent le **même nombre**, « Double ! » s'affiche (pastille verte), les dés concernés **brillent** et un carillon sonne ; au troisième identique, « Triple ! » (pastille orange, les trois dés dorés, avec un feu d'artifice sonore). Comme pour l'[[obstacle à seuil|Plateau-et-cases]], seuls les nombres comptent (normal, doré ★, maudit ☠ : un 5 et un 5★ font un double) ; ni 0, ni face vierge, ni Pièces, Dette ou Échange.
- *Un dé double qui tombe sur un **6 et un 7** cache une petite surprise : à essayer entre amis.*
- Le pion ne part qu'**une fois le total affiché**.
- Le résultat fait avancer un pion du propriétaire (ou un pion sans propriétaire) à 25 blocs au plus, 1,5 s après le total : voir [[Pions|Pions]]. En partie, seul le pion dont c'est le tour bouge : voir [[Déroulement d'une partie|Deroulement-d-une-partie]].
- **Un seul lancer.** En partie (le dé de son tour, le dé de l'ordre de jeu), le premier dé lancé est le lancer, quel qu'il soit (un Double ou Triple dé est un seul lancer) : un autre dé est refusé (« Tu as déjà lancé ton dé », il reste en main, rien n'est dépensé) tant que ce dé roule et une fois son résultat compté. On relance quand c'est prévu : module Relance ou Chanceux (dans le même lancer), faces vierges (rien ne se passe : on relance), case Rejouer, « Rejouer » du Magnéto de Party, tour suivant. Hors partie, rien ne change.

## Après le lancer

- Un dé lancé disparaît **2 s** après son résultat (petit feu d'artifice bleu et jaune). Un dé portant le module **Infini** revient à son lanceur.
- N'importe qui peut faire disparaître un dé en le frappant accroupi.
- `/kill` et le vide retirent aussi un dé (un dé Infini revient à son propriétaire s'il est connecté).

## Faces de dé

Les faces servent à graver des dés sur mesure dans la [[Forge à dés|Forge-a-des]].

<img src="media/des-faces.png" width="624" alt="Face vierge, faces 1 à 10, faces dorées 1 à 10, faces maudites 1 à 3">

| Face | Valeurs | Valeur sur le dé forgé | Affichage |
|---|---|---|---|
| **Face de dé vierge** | — | **0** (face vide) | `–` |
| **Face de dé** | 1 à 10 | sa valeur | `3` |
| **Face de dé dorée** | 1 à 10 | sa valeur | `3★` (or) |
| **Face de dé maudite** | 1 à 3 | sa valeur | `3☠` (violet) |

- **Obtenir** :
  - 4 Faces vierges : 2 **lingots de fer** + 2 **quartz du Nether** en carré (`IQ` / `QI`).
  - **Tailleur de pierre** : 1 Face vierge → 1 face au choix (toutes les faces ci-dessus, et la Face 0), et toute face → 1 Face vierge.
- **Utiliser** : dans la Forge à dés uniquement.
- Les faces dorées et maudites donnent pour l'instant **la même valeur** qu'une face normale ; seul l'affichage change.

<img src="media/des-recette-faces-vierges.png" width="282" alt="2 lingots de fer + 2 quartz : 4 faces vierges">

## Faces spéciales

<img src="media/des-faces-speciales.png" width="568" alt="Face 0, face Échange, faces Pièces +1 à +10, faces Dette −1 à −10">

En plus des nombres, la Forge à dés accepte quatre sortes de faces.

| Face | Effet | Obtenir |
|---|---|---|
| **Face 0** | laisse le pion sur place et fait rejouer l'effet de la case où il se trouve | tailleur de pierre, dans une face vierge (comme les autres nombres) |
| **Pièces +1 à +10** | donnent au lanceur autant de Pièces de la partie (l'objet choisi dans le [Contrôleur de Party](Deroulement-d-une-partie)), **prises dans son stockage** : s'il en a moins, le lanceur reçoit ce qu'il a (« le stockage est vide » à 0). *Pièces doublées* double le gain, le supplément venant aussi du stockage. Hors partie : rien | +1 : face vierge + Pièce (sans forme) ; les autres valeurs au tailleur de pierre, à partir d'une face Pièces |
| **Dette −1 à −10** | retirent autant de Pièces au lanceur, sans jamais prendre plus que ce qu'il possède ; elles vont dans le stockage de la partie. Hors partie : rien | −1 : face vierge + œil d'araignée ; les autres valeurs au tailleur de pierre, à partir d'une face Dette |
| **Échange** | le pion permute avec celui d'un autre joueur, choisi par le lanceur dans une petite fenêtre (au hasard s'il ne répond pas en **15 s**) ; chacun se retrouve sur la case de l'autre, sans en déclencher l'effet | face vierge + perle de l'Ender |

- Avec les faces Pièces, Dette et Échange, le pion ne se déplace pas et le tour se termine.

## Modules de dé

<img src="media/des-modules.png" width="456" alt="Modules : Lent, Au choix, Infini, Chanceux, Relance, Inversé, Passe-partout, Tête chercheuse">

Un module est une propriété du dé entier. Un dé peut en porter plusieurs ; ils sont listés dans son infobulle (une ligne par module, en rouge pour un module négatif) et rappelés par de petits pictogrammes sur son icône.

| Module | Effet | Ingrédient (+ face vierge, sans forme) |
|---|---|---|
| **Lent** | le dé tourne lentement en montrant ses faces ; son lanceur le frappe pour l'arrêter sur la face affichée (il s'arrête seul après 10 s) | horloge |
| **Au choix** | le lanceur choisit la face | boussole |
| **Infini** | le dé revient à son lanceur après le lancer | éclat d'écho |
| **Chanceux** (cumulable, jusqu'à 5) | lancé une fois de plus par module ; le lanceur garde le résultat qu'il préfère | patte de lapin |
| **Relance** (cumulable, jusqu'à 5) | stop ou encore : après le résultat, le lanceur le garde ou relance, une fois par module | charge de vent |
| **Inversé** (négatif) | le pion recule du nombre obtenu, et les pièces gagnées sont perdues (et inversement) | œil d'araignée fermenté |
| **Passe-partout** | pendant ce déplacement, le pion ignore les cases Stop et les haltes boutique | crochet |
| **Tête chercheuse** | aux embranchements, le pion choisit tout seul, au hasard | œil de l'Ender |

- **Combiner** : Au choix l'emporte sur Lent, Chanceux et Relance. Lent s'applique à chaque lancer. Chanceux propose d'abord ses résultats, puis Relance permet de tout relancer. Inversé s'applique au résultat final.
- **Poser un module** :
  - dans la [[Forge à dés|Forge-a-des]] : quatre emplacements de module entourent le vortex ; chaque dé forgé porte les modules présents, qui ne sont pas consommés ; la quantité placée est celle que le dé reçoit ;
  - à l'établi : un dé (simple, forgé, Double ou Triple) + un ou plusieurs objets module → le même dé avec ces modules en plus ; les objets module restent dans la grille.

## Dé forgé

- **Obtenir** : [[Forge à dés|Forge-a-des]].
- **Utiliser** : se lance comme un Dé simple, mais tire une de **ses** faces (1 à 12 faces). Chaque face a un **poids** : une face gravée 10 fois sort 10 fois plus souvent qu'une face gravée une fois.
- L'infobulle liste les faces et leurs poids : `Faces : 1, 3 ×10, 5★, 2☠, –`.
- Deux dés forgés avec les mêmes faces et les mêmes poids s'empilent.
- **Astuces** : une seule face = un dé truqué qui sort toujours la même valeur ; une face vierge = un « 0 » possible.
