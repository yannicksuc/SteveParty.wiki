# Boutiques

Tenez une vraie boutique : un [[Marchand caché|Marchand-cache]] vend les offres de vos étals, puise dans vos coffres et range l'argent dans vos caisses.

<p>
<img src="media/boutiques-ensemble.jpg" width="640" alt="Une boutique complète : marchand, étal, coffre et caisse">
</p>

**Les 4 pièces d'une boutique** (toutes liées au même marchand avec la [Clé du Marchand](#clé-du-marchand-shopkeeper-key)) :

| Pièce | Rôle |
|---|---|
| [Marchand caché](Marchand-cache) | Le vendeur : clic droit dessus pour acheter. |
| Étal du marchand | Les offres : prix et marchandise. |
| Coffre, tonneau… (tout bloc à inventaire) | Le stock : c'est là que la marchandise est prise. |
| Caisse enregistreuse | L'argent : les paiements y arrivent. |

## Installer une boutique en 4 étapes

1. **Clic droit sur le marchand** avec une Clé du Marchand : la clé est liée (elle brille). Le premier joueur qui lie une clé devient **propriétaire** du marchand.
2. **Clic droit sur chaque bloc** avec la clé : étal, coffre(s) de stock, caisse(s). Un 2e clic délie le bloc.
3. **Remplissez l'étal** (prix + marchandise) et **le coffre** (le vrai stock).
4. Les clients font **clic droit sur le marchand** et achètent.

<img src="media/boutiques-etape-4-acheter.jpg" width="400" alt="Écran d'échange du marchand">

## Étal du marchand (Trading Stall)

- **Obtenir** : 2 tapis de laine (n'importe quelle couleur) au-dessus de 2 tonneaux. Le 1er tapis donne la couleur 1 de l'auvent, le 2e la couleur 2.

  | | |
  |---|---|
  | Tapis | Tapis |
  | Tonneau | Tonneau |

- **Utiliser** : clic droit (en tenant une Clé du Marchand) ouvre l'interface. Chaque colonne est une offre, 9 au maximum :

  <img src="media/boutiques-interface-etal.png" width="640" alt="Interface de l'étal annotée">

  - **Ligne du haut** : la marchandise vendue (quantité comprise). Elle s'affiche aussi posée sur le dessus de l'étal.
  - **Prix 1 et Prix 2** : ce que paie le client. Si seul Prix 2 est rempli, il sert de Prix 1.
  - Le prix doit correspondre **exactement** : une épée enchantée n'est pas une épée simple, un objet renommé n'est pas l'objet d'origine.
  - L'objet de la ligne du haut n'est qu'un modèle : la vente prend le même objet (mêmes composants) **dans les coffres liés**. Sans stock, l'offre est grisée.
  - **Emplacement Bloc du déguisement** (à droite) : mettez-y le bloc dont les marchands voisins sont déguisés. Les marchands ainsi déguisés, à 5 blocs ou moins, sont rattachés à l'étal (ils arrêtent de se promener). Ce rattachement n'est pas sauvegardé : pour vendre, liez quand même l'étal avec la clé.
- **Bouton de mode** (sous l'emplacement du déguisement), un clic pour changer :

  | Icône | Mode | Effet |
  |---|---|---|
  | Émeraude | Boutique libre | Achats illimités tant qu'il y a du stock. |
  | Poudre de redstone | Une vente par signal, en attente | Offres verrouillées : grisées, avec « En attente d'un signal redstone ». |
  | Torche de redstone | Une vente par signal, vente disponible | Une seule vente possible, puis l'étal se reverrouille. |

- **Redstone** (entrée seulement, mode « Une vente par signal ») :
  - Chaque front montant (le signal s'allume) sur l'étal autorise **1 vente**. Au maximum 1 vente en attente : les impulsions en trop sont perdues.
  - Changer de mode reverrouille l'étal. Poser l'étal contre un bloc déjà alimenté ne compte pas comme une impulsion.

- **Astuces** :
  - Se casse plus vite à la hache. Cassé, l'étal tombe avec ses couleurs et tout son contenu.
  - Branchez un bouton, une plaque de pression ou un mini-jeu sur l'étal pour faire « gagner » un achat.

## Caisse enregistreuse (Cash Register)

- **Obtenir** : 1 caisse. Se récupère avec une pioche en fer ou mieux (sinon rien ne tombe).

  | | | |
  |---|---|---|
  | bouton en pierre | bouton en pierre | bouton en pierre |
  | lingot d'or | coffre | lingot d'or |
  | lingot de fer | lingot de fer | lingot de fer |
- **Utiliser** : 27 emplacements. Après chaque vente, le paiement réellement donné par le client (composants compris) est rangé dans les caisses liées, dans l'ordre. Si toutes sont pleines ou absentes, le paiement **tombe au sol** près du marchand : il n'est jamais détruit.
- **Redstone** : à chaque vente, **chaque** caisse liée émet un signal de puissance 15 pendant 4 ticks (0,2 s).
- **Astuces** :
  - Cassée, la caisse lâche son contenu.
  - Le signal de la caisse peut compter les ventes ou rallumer un « Une vente par signal » ailleurs.

## Clé du Marchand (Shopkeeper Key)

<img src="media/boutiques-icone-cle.png" width="64" alt="Clé du Marchand">

- **Obtenir** : 1 clé, en colonne. Ne s'empile pas.

  | |
  |---|
  | [fragment d'étoile](Etoiles) (n'importe quelle couleur) |
  | lingot d'or |
  | pépite d'or |
- **Utiliser** :
  - **Clic droit sur un marchand** : lie la clé à ce marchand (brillance). Re-clic sur le même marchand : délie la clé.
  - **Clic droit sur un bloc** avec une clé liée : lie ou délie ce bloc (étal, caisse, coffre…). La clé garde la liste des blocs liés, resynchronisée toutes les 0,5 s (plusieurs clés d'un même marchand restent d'accord).
  - Les liens valent pour la dimension du bloc : un marchand n'utilise que les blocs de sa dimension.

## Propriétaire et protections

- **Propriétaire** : le premier joueur qui lie une clé au marchand. Ensuite, seul lui peut lier une clé à ce marchand ou lier/délier ses blocs (sinon : « Ce marchand appartient à un autre joueur. »).
- **Ouvrir l'étal ou la caisse** :

  | Situation du bloc | Qui peut l'ouvrir |
  |---|---|
  | Lié à aucun marchand | Tout joueur tenant une Clé du Marchand (pour l'installer). |
  | Lié à un marchand avec propriétaire | Le propriétaire, avec n'importe quelle Clé du Marchand en main. |
  | Lié à un marchand sans propriétaire (vieille sauvegarde) | Un joueur tenant une clé liée à ce marchand. |
  | Toujours | Joueurs en créatif et opérateurs. |

- **Un client à la fois** : si un autre joueur est en train d'acheter, message « Le marchand est occupé. ». L'écran d'échange se ferme si le client meurt, change de dimension ou s'éloigne (portée normale + 4 blocs).
- **Contre la triche** : le stock est revérifié au moment de prendre l'objet ; une offre sans stock ou verrouillée est grisée en direct (vérifiée toutes les 0,5 s).
- **Marchand mort** : son propriétaire et tous ses liens sont oubliés ; les blocs peuvent être repris par un autre marchand.
- **Boutique protégée** (marchand avec propriétaire) : ses étals, caisses et coffres de stock liés ne peuvent être **cassés** que par le propriétaire (ou un opérateur en créatif) ; ses coffres de stock ne s'ouvrent que pour le propriétaire, un joueur en créatif ou un opérateur. Les explosions les épargnent, les entonnoirs (et wagonnets à entonnoir) n'y prennent rien. Refus : « Ce bloc appartient à la boutique d'un autre joueur. »
- **Bloc cassé** : ses liens sont supprimés ; un bloc reposé au même endroit repart non lié.

## Astuces

- Le marchand n'ouvre son écran que s'il a **au moins un coffre de stock lié** et **au moins une offre** sur un étal lié, ou des échanges de villageois (marchand issu d'un [[Bloc de villageois|Marchand-cache]]).
- Une boutique **sans propriétaire** n'est pas protégée : n'importe qui peut casser ses blocs (le contenu tombe au sol).
- Voir aussi : [[Marchand caché|Marchand-cache]] pour obtenir un marchand et tout sur son carton.
