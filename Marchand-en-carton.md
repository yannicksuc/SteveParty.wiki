# Marchand en carton

Un villageois caché dans un carton déguisé en bloc : il sort la tête quand un joueur approche et vend les offres de votre [[boutique|Boutiques]].

<img src="media/marchand-etats.jpg" width="100%" alt="Le même marchand : fermé en botte de foin, ouvert, sans bandana">

*Fermé (déguisé en botte de foin) → ouvert → sans bandana.*

## Obtenir un marchand

**1. Le Bloc de villageois** <img src="media/marchand-icone-bloc-villageois.png" width="32" alt="Bloc de villageois">

<img src="media/marchand-piston.jpg" width="600" alt="Piston au-dessus d'un villageois, avant et après">

*Avant / après le piston.*

- Un **piston tourné vers le bas** qui s'étend sur la tête d'un **villageois adulte** (pieds du villageois 2 blocs sous le piston) le transforme en Bloc de villageois. La case de ses pieds doit être vide (air, herbe haute…). Pas avec un bébé.
- Aussi dans l'onglet créatif **Steve Party : créatures**. Pas de recette.
- Le bloc tombe comme du sable, se casse à la main en 1,5 s (il supplie) et se ramasse avec son villageois dedans ; un piston collant l'en fait ressortir. Il est vivant : ~70 réactions, voir [Bloc de villageois](Objets-divers#bloc-de-villageois).

**Œuf d'apparition de Marchand en carton** <img src="media/marchand-icone-oeuf.png" width="32" alt="Œuf d'apparition de Marchand en carton">

- Fait apparaître un marchand dans une boîte tirée au hasard : chaque **ligne** de la liste a la même chance, puis un bloc est tiré dans son groupe (liste : `data/steveparty/boxed_trader/box_blocks.json`).

  | Famille | Lignes de la liste (« · » sépare les lignes ; un groupe = une ligne) |
  |---|---|
  | Nature | bloc de champignon rouge · nylium carmin · bloc d'herbe · bloc de mousse · blocs de corail (groupe) · citrouille sculptée · nid d'abeilles · botte de foin · pastèque |
  | Couleurs | laines (groupe) · terres cuites émaillées, 16 couleurs (groupe) |
  | Bois | bûches de l'Overworld + tiges carmin et biscornue (groupe) · planches (groupe) |
  | Pierre | pierres taillées · pierre · tuf ciselé · briques de prismarine · pilier de purpur · pierre de l'End |
  | Minerais | blocs de fer, or, émeraude, redstone, diamant, lapis-lazuli, cuivre, netherite, charbon (groupe) · cuivre ciselé, 4 oxydations (groupe) |
  | Ateliers | bibliothèque · métier à tisser · fourneau · haut fourneau · table de forgeron · table d'archerie · table de cartographie · bloc musical · établi · tonneau (debout) |

**2. La chute**

- Posez le Bloc de villageois **sur le bloc à imiter**, puis **tombez dessus** de assez haut : les deux blocs disparaissent et un Marchand en carton apparaît, déguisé en ce bloc, tourné vers vous.
- C'est un marchand en carton neutre, qui vend avec le système de [[boutique|Boutiques]] (étals, coffres de stock, Clé du Marchand). Le villageois écrasé, lui, disparaît avec le bloc : ses échanges et son métier ne passent pas au marchand.
- Hauteur de chute minimale = **10 + 4 × dureté** du bloc sous le Bloc de villageois :

  | Bloc à imiter | Chute minimale |
  |---|---|
  | Terre, botte de foin (0,5) | 12 blocs |
  | Pierre (1,5) | 16 blocs |
  | Planches, roche (2) | 18 blocs |
  | Établi (2,5) | 20 blocs |
  | Bloc d'or, ardoise des abîmes (3) | 22 blocs |
  | Bloc de fer (5) | 30 blocs |
  | Obsidienne (50) | 210 blocs |

- Conditions : le bloc à imiter est un **cube plein** et cassable (pas de bedrock, barrière…), vous n'êtes **ni en aventure ni en spectateur**, et vous avez le droit de modifier cet endroit (protection du spawn, bordure du monde).
- En commande : `/summon steveparty:boxed_trader ~ ~ ~ {blockState:'{"Name":"minecraft:hay_block"}'}` (sans `blockState`, il est déguisé en bloc d'or).

## Le carton

<p>
<img src="media/marchand-ouverture-etabli.gif" width="240" alt="Ouverture et fermeture du carton déguisé en établi">
<img src="media/marchand-deguisements.jpg" width="400" alt="Plusieurs marchands fermés, déguisés en blocs différents">
</p>

- **Déguisement** : le carton prend les textures du bloc imité (n'importe quel cube plein). Fermé, il fait les sons de ce bloc quand on le frappe ou le tue.
- **Ouvert / fermé** : ses 4 rabats s'ouvrent un par un (1,6 s) et le marchand sort dès qu'un joueur (pas spectateur) est à **15 blocs ou moins**. Un joueur **accroupi** ne le fait pas sortir (sauf s'il porte un bandana). Sinon il se referme (1,1 s).
- **Toujours fermé** : s'il est tenu **en laisse**, et pendant 20 s après un vol de bandana.
- **Alignement** : en se fermant il se recale au centre du bloc libre le plus proche (avec un sol plein dessous) et tourne d'un quart de tour exact : il ressemble à un vrai bloc. Fermé, on ne peut pas le pousser.
- Sons : « pouf » de poisson-globe à l'ouverture, puis son de pose du bloc à la fermeture.
- 20 points de vie, ne disparaît jamais tout seul.

## Bandanas

<img src="media/marchand-bandanas.jpg" width="640" alt="Les 5 couleurs de bandana">

- Chaque marchand naît avec un bandana tiré au hasard parmi **5 couleurs** : Turquoise, Bleu, Rose, Orange, Jaune.

**Voler le bandana**

<p>
<img src="media/marchand-vol-avant.jpg" width="160" alt="Marchand avec bandana">
<img src="media/marchand-vol-choc.jpg" width="160" alt="Choqué, bandana volé">
<img src="media/marchand-vol-ferme.jpg" width="160" alt="Il se cache">
<img src="media/marchand-vol-rendu.jpg" width="160" alt="Bandana rendu">
</p>

- **Cisailles** + clic droit sur un marchand **ouvert** qui a son bandana : le bandana tombe (de sa couleur), les cisailles perdent 1 de durabilité (sauf en créatif). Il reste chauve, fait une tête choquée (1,3 s), puis **se cache 20 s**, même si vous êtes à côté. Un client en cours d'achat est renvoyé.
- **Rendre un bandana** : clic droit avec un Bandana sur un marchand ouvert et chauve. Il le met, **prend sa couleur** et rit. Le bandana est consommé (sauf en créatif). Astuce : c'est la seule façon de changer la couleur d'un marchand.

**Porter le bandana**

<p>
<img src="media/marchand-icones-bandanas.png" width="400" alt="Les 5 Bandanas (objet)">
</p>
<p>
<img src="media/marchand-joueur-bandanas.jpg" width="500" alt="Joueur portant chaque bandana">
</p>

- Le Bandana s'équipe sur la **tête** (aucune protection). Ne s'empile pas. Pas de recette : on l'obtient seulement en le volant.
- C'est l'ingrédient de la [[Cartouche Boutique|Plateau-et-cases#cartouche-boutique]] (Cartouche + bandana).
- Les marchands **ignorent** les joueurs qui en portent un : ils ne les regardent pas, ne leur font pas de petites animations et ne sont pas contents de les voir. Ils s'ouvrent quand même pour eux, même accroupis, et leur vendent normalement.

## Costume de carton

- **Obtenir** : aux **cisailles**, sur un Marchand en carton ouvert qui a **déjà perdu son bandana** : on lui vole l'apparence de sa boîte, qui tombe sous forme de « Costume de carton » de la même matière (or, planches…). Un costume qui ne vient pas d'un marchand (onglet créatif) a l'apparence d'une **ruche**.
- Le marchand **garde sa boîte**, mais elle s'affiche désormais en damier violet et noir. Choqué, il se referme **20 s**, puis reprend ses habitudes (il se cache, il vend). Le tondre à nouveau ne donne rien.
- **Lui rendre une apparence** : clic droit sur lui avec un Costume de carton ou avec un **bloc plein** en main : il en fait sa nouvelle boîte, au lieu d'ouvrir sa boutique.
- **Porter** : le costume se porte comme un plastron (clic droit) : la boîte monte jusqu'au menton, les bras sortent par les trous sur les côtés. Les Marchands en carton prennent celui qui le porte pour l'un des leurs et ne réagissent pas à sa présence.
- **Se cacher** : accroupi, le joueur s'enfonce dans la boîte, qui tombe au sol et se referme : on ne voit plus qu'un bloc, sans nom au-dessus, et de l'intérieur on regarde par une fente rectangulaire.
- Caché, on peut toujours marcher accroupi et sauter ; mais dès qu'on reste immobile plus de **deux secondes** au sol, la boîte glisse d'elle-même au centre de la case et devient un **vrai bloc** : les autres joueurs et les créatures peuvent marcher et sauter dessus, sans pouvoir la pousser. Dès qu'on bouge ou qu'on se relève, on redevient un joueur ordinaire.
- Les monstres ne remarquent un joueur caché que de tout près, et abandonnent leur poursuite.

## Petites animations

- **Ouvert** : toutes les **6 à 15 s**, une animation au hasard (jamais deux fois la même d'affilée). Pas pendant les 3 s après l'ouverture, ni quand il marche ou qu'un client achète.

  | | | | | |
  |---|---|---|---|---|
  | <img src="media/marchand-anim-peek.gif" width="120"><br>Coup d'œil | <img src="media/marchand-anim-coucou.gif" width="120"><br>Coucou | <img src="media/marchand-anim-shimmy.gif" width="120"><br>Déhanché | <img src="media/marchand-anim-tap.gif" width="120"><br>Tapotement | <img src="media/marchand-anim-yawn.gif" width="120"><br>Bâillement |
  | <img src="media/marchand-anim-sneeze.gif" width="120"><br>Éternuement | <img src="media/marchand-anim-wave.gif" width="120"><br>Salut | <img src="media/marchand-anim-laugh.gif" width="120"><br>Rire | <img src="media/marchand-anim-balance.gif" width="120"><br>Équilibre | <img src="media/marchand-anim-bonk.gif" width="120"><br>Bonk (étoiles) |

- **Réactions** : content quand un client ouvre l'écran d'échange, choqué quand on vole son bandana, rire quand on le lui rend.

  <img src="media/marchand-anim-happy.gif" width="120" alt="Content"> <img src="media/marchand-anim-shocked.gif" width="120" alt="Choqué">

- **Caché (rare)** : toutes les **30 à 90 s**, seulement si un joueur sans bandana est à 24 blocs ou moins, le carton trahit quelqu'un dedans.

  | | | |
  |---|---|---|
  | <img src="media/marchand-cache-peek.gif" width="120"><br>Il jette un œil | <img src="media/marchand-cache-hop.gif" width="120"><br>Petit saut | <img src="media/marchand-cache-breath.gif" width="120"><br>Il respire |

## Promenade

<p>
<img src="media/marchand-marche.gif" width="160" alt="Démarche du carton">
<img src="media/marchand-errance.gif" width="400" alt="Marchands qui se promènent">
</p>

[▶ Vidéo complète](media/marchand-errance.mp4)

- Un marchand **sans boutique** (aucun propriétaire, aucun bloc lié) se promène à **16 blocs** maximum de son point d'apparition, en se dandinant.
- Seulement quand il est ouvert (donc avec un joueur à 15 blocs) et libre : pas de client, pas d'animation en cours, pas de laisse.
- Il évite l'eau, le feu et les chutes de plus d'un bloc.
- Dès qu'une clé lui est liée, il reste en place.

## Acheter

- **Clic droit** sur le marchand (ouvert ou fermé) : écran d'échange avec les offres de ses étals. Voir [[Boutiques|Boutiques]] pour l'installation, le stock et l'argent.
- Un seul client à la fois (« Le marchand est occupé. »).
- Sur le plateau, c'est la case Boutique qui fait apparaître son propre marchand, voir [Sur le plateau](#sur-le-plateau). Les marchands du monde n'y jouent aucun rôle.
- Clic droit avec une [[Clé du Marchand|Boutiques]], une laisse, des cisailles ou un bandana : action de l'objet à la place (cisailles : le bandana d'abord, puis l'apparence de la boîte, voir [Costume de carton](#costume-de-carton) ; sur un marchand à la boîte en damier, un Costume de carton ou un bloc plein lui rend une apparence).

## Sur le plateau

- Une case [[Boutique|Plateau-et-cases#cartouche-boutique]] fait apparaître **son** Marchand en carton quand un pion s'y arrête (ou passe, sur un point de déclenchement) : un hologramme, sur le Repère de la case ou à côté d'elle, qui vend les offres réglées dans la cartouche et disparaît à la fin des achats.
- On ne peut ni le frapper, ni le tondre, ni lui parler : seul le joueur du pion achète, par l'écran qui s'ouvre tout seul.
- Un vrai Étal du marchand juste devant lui affiche ses offres le temps de l'arrêt ; sinon il apporte le sien.
- La limite d'achats par arrêt ne vaut que pour lui. Les marchands du monde (étals, coffres, caisses, Clé du Marchand) restent une boutique libre entre joueurs, sans limite.

## Astuces

- Pour une boutique discrète, déguisez-le comme les blocs autour (foin au marché, planches dans une échoppe).
- Une laisse le garde fermé : pratique pour le déplacer sans qu'il s'ouvre.
- Accroupi, on passe près de lui sans le faire sortir.
- Un marchand transformé en [[pion|Pions]] reste sorti et ne vend rien.
- Tué, il oublie son propriétaire et tous ses liens de boutique.
