# Dés

On lance un dé sur un mob ou un joueur : il flotte au-dessus de sa tête, tourne, s'arrête sur une valeur et fait avancer le [[pion|Pions]] de son propriétaire.

<img src="media/des-lancer-sequence.jpg" width="100%" alt="Le dé visé sur un cochon, qui tourne au-dessus de lui, puis arrêté avec le résultat dans le chat">

*Viser → le dé tourne → résultat dans le chat.*

## Les dés

<img src="media/des-icones.png" width="336" alt="Dé par défaut, dé double, dé triple">

| Dé | Nombre de dés lancés | Valeurs |
|---|---|---|
| **Dé par défaut** | 1 | 1 à 10, uniforme |
| **Dé double** | 2, liés | somme des 2 (2 à 20) |
| **Dé triple** | 3, liés | somme des 3 (3 à 30) |
| **Dé forgé** | 1 | ses propres faces, voir [Forge à dés](Forge-a-des) |

Empilables par 64. Onglet créatif **Fête de Steve**.

## Obtenir

<p>
<img src="media/des-recette-de.png" width="336" alt="8 lingots de fer autour d'une charge de vent : 1 dé">
<img src="media/des-recette-de-double.png" width="336" alt="2 dés : 1 dé double">
<img src="media/des-recette-de-triple.png" width="336" alt="3 dés : 1 dé triple">
</p>

| Résultat | Recette |
|---|---|
| 1 Dé par défaut | 8 **lingots de fer** autour d'une **charge de vent** |
| 1 Dé double | 2 Dés par défaut (sans forme) |
| 1 Dé triple | 3 Dés par défaut, ou 1 Dé double + 1 Dé par défaut (sans forme) |
| 2 Dés par défaut | 1 Dé double (sans forme) |
| 3 Dés par défaut | 1 Dé triple (sans forme) |

Un **dé forgé** ne peut pas servir à faire un dé double ou triple.

## Lancer

- **Clic droit** : le dé part devant vous et vise le **mob le plus proche** dans un rayon de **20 blocs**. **Accroupi** : il vise le **joueur** le plus proche.
- Il se place au-dessus de la tête de sa cible et la suit tant qu'il tourne. Le lanceur en est le **propriétaire**.
- **Frapper** le dé : il s'arrête (ou repart s'il est arrêté). Un dé double ou triple s'arrête d'un bloc : frapper l'un arrête les autres.
- À l'arrêt, les joueurs à **20 blocs** voient dans le chat : « 7 a été obtenu sur le dé de Steve ». Pour un dé double ou triple, un seul message avec la **somme**, quand tous sont arrêtés.
- Le résultat fait avancer un pion du propriétaire (ou un pion sans propriétaire) à 25 blocs au plus, 1,5 s après : voir [[Pions|Pions]]. En partie, seul le pion dont c'est le tour bouge : voir [[Déroulement d'une partie|Deroulement-d-une-partie]].

## Explosion et Infinité

| | Dé normal | Dé avec **Infinité** |
|---|---|---|
| Au lancer | consommé | consommé |
| Après l'arrêt | disparaît **2 s** plus tard (petit feu d'artifice bleu et jaune) : **perdu** | reste en l'air, on peut le relancer en le frappant autant de fois qu'on veut |
| Frappé en étant **accroupi** | disparaît, perdu | disparaît et **revient** : au propriétaire s'il est connecté, sinon à celui qui l'a frappé |
| Relancé en le frappant après l'arrêt | disparaît (il fallait le relancer dans la seconde) | repart |

- **Obtenir Infinité** : enclume + livre enchanté **Infinité** (pas de table d'enchantement).

- **Astuces** :
  - Un dé Infinité est réutilisable à vie : c'est le dé du maître du jeu.
  - N'importe qui peut faire disparaître un dé en le frappant accroupi.
  - `/kill` et le vide retirent aussi un dé (un dé Infinité revient à son propriétaire s'il est connecté).

## Faces de dé

Les faces servent à graver des dés sur mesure dans la [[Forge à dés|Forge-a-des]].

<img src="media/des-faces.png" width="624" alt="Face vierge, faces 1 à 10, faces premium 1 à 10, faces maudites 1 à 3">

| Face | Valeurs | Valeur sur le dé forgé | Affichage |
|---|---|---|---|
| **Face de dé vierge** | — | **0** (face vide) | `–` |
| **Face de dé** | 1 à 10 | sa valeur | `3` |
| **Face de dé premium** | 1 à 10 | sa valeur | `3★` (or) |
| **Face de dé maudite** | 1 à 3 | sa valeur | `3☠` (violet) |

- **Obtenir** :
  - 4 Faces vierges : 2 **lingots de fer** + 2 **quartz du Nether** en carré (`IQ` / `QI`).
  - **Tailleur de pierre** : 1 Face vierge → 1 face au choix (toutes les faces ci-dessus), et toute face → 1 Face vierge.
- **Utiliser** : dans la Forge à dés uniquement.
- Les faces premium et maudites donnent pour l'instant **la même valeur** qu'une face normale ; seul l'affichage change.

<img src="media/des-recette-faces-vierges.png" width="282" alt="2 lingots de fer + 2 quartz : 4 faces vierges">

## Dé forgé

- **Obtenir** : [[Forge à dés|Forge-a-des]].
- **Utiliser** : se lance comme un Dé par défaut, mais tire une de **ses** faces (1 à 12 faces). Chaque face a un **poids** : une face gravée 10 fois sort 10 fois plus souvent qu'une face gravée une fois.
- L'infobulle liste les faces et leurs poids : `Faces : 1, 3 ×10, 5★, 2☠, –`.
- Deux dés forgés avec les mêmes faces et les mêmes poids s'empilent.
- **Astuces** : une seule face = un dé truqué qui sort toujours la même valeur ; une face vierge = un « 0 » possible.
