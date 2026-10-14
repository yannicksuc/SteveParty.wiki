# Pie

Une pie noir et blanc, ailes et longue queue aux reflets bleu-vert. Nom anglais : **Magpie**. Il y en a deux sortes :

- la **pie sauvage**, qui vit dans les forêts et vole d'arbre en arbre ([plus bas](#les-pies-sauvages)) ;
- la **gardienne de la [Cagnotte](Plateau-et-cases#cagnotte)**, qui vit sur le nid lié à la case et ne quitte pas sa cagnotte des yeux.

<img src="media/pie-nid.png" width="560" alt="La pie sur son nid, à côté d'une case Cagnotte">

| | |
|---|---|
| Où | sur le **Nid de pie** lié à une cartouche Cagnotte |
| Vie | aucune : elle fait partie de la case, rien ne la blesse |
| Butin | aucun |

## Le nid

- **Obtenir** : *Nid de pie* = 3 bâtons + 1 plume (sans forme), onglet **Steve Party : créatures** ; ou dans les arbres des forêts (plus bas). Bloc de brindilles tressées, **tourné vers celui qui le pose**. Il se casse vite à la **hache** ou à la **houe**, plus lentement à la main, et se récupère toujours (avec ce qu'il contient).
- **Il garde des objets** : clic droit avec des **pièces** ou un **objet brillant** (lingots et pépites d'or, de fer, de cuivre, minerais bruts, diamant, émeraude, lapis, redstone, éclat d'améthyste, pièces : le tag `steveparty:shiny`, le même que le Frousseux) pour les y mettre, la pile entière (accroupi : un seul). Main vide : on reprend le dernier objet, puis les pièces. Un comparateur lit sa pile.
- **27 emplacements de 256** : comme un coffre, mais chaque emplacement tient jusqu'à **256** objets d'une même sorte. Un objet déjà présent rejoint son emplacement ; une nouvelle sorte prend le suivant libre, dans l'ordre d'arrivée. Un **entonnoir** au-dessus le remplit, un entonnoir en dessous le vide (sauf le nid d'une cagnotte). Cassé, il lâche tout en piles normales.
- **Voir ce qu'il contient** : en regardant le nid, en partie ou non, un petit panneau au-dessus montre ses objets, icône et nombre, 4 à la fois ; à le regarder plus longtemps, il passe aux suivants en boucle (des points indiquent où on en est). De loin ou hors de vue, la même carte à gauche de l'écran. Un nid vide ne montre rien.
- **La pile** : chaque objet du nid, pièce ou non, ajoute une pièce à la pile qui monte du nid, aussi haut qu'il faut (64 pièces dessinées au plus). Elle ne gêne rien : on peut poser un bloc au-dessus, la pile passe au travers.
- **Lié** à une cartouche [Cagnotte](Plateau-et-cases#cagnotte) (clic sur le nid avec la cartouche, ou au Pinceau depuis la case), il devient le nid de cette cagnotte : **tout ce qu'il contient est la cagnotte**. Les mises y arrivent en vraies pièces, ce qu'on y met est à la cagnotte (les pièces jusqu'au plafond), et le gagnant emporte tout, nid vidé. Personne ne reprend rien dans le nid d'une cagnotte (« La pie garde la cagnotte ») ; à la fin de la partie, ses pièces retournent au stockage de la case. Un nid posé près d'une case n'est jamais lié tout seul.
- Plusieurs cagnottes ont chacune leur nid. Délié (cartouche retirée ou liée à un autre nid), il redevient un nid ordinaire et garde ce qu'il contient ; cassé, il lâche tout.

<img src="media/pie-nid-pile.png" width="560" alt="Des nids de pie avec 0, 3, 10, 30 et 64 pièces ; un bloc posé au-dessus d'une haute pile">

## La pie

- Elle **apparaît** sur le nid dès que la case a sa cartouche Cagnotte liée à ce nid, et **s'en va** (petit nuage) quand la cartouche, le lien ou le nid disparaît. Elle n'est pas une créature invoquée pour un moment : elle reste tant que la case est une cagnotte, sauvegardée avec le monde.
- **Au passage d'un pion**, elle s'envole jusqu'à lui, prend la mise et la rapporte au nid, une pièce au bec.
- **Au gain**, elle apporte la cagnotte au gagnant : les pièces jaillissent au-dessus de son pion.
- Perchée, elle regarde autour d'elle et agite la queue. Elle ne marche pas et ne cherche aucun chemin : ses vols sont tracés d'avance, pour ménager le serveur. Rien ne la blesse et on ne peut pas la frapper. Ce n'est pas un animal : les graines ne lui font rien, elle ne se reproduit jamais.

## Les pies sauvages

<img src="media/pie-variantes.png" width="800" alt="Les six couleurs de pies sauvages alignées">

| | |
|---|---|
| Où | les forêts : toutes les forêts (bouleaux, chênes noirs, fleurie, bosquet compris), toutes les taïgas, le bosquet de cerisiers et la forêt balayée par les vents ; par 1 à 3, le jour |
| Vie | 4 (2 cœurs) |
| Butin | 1 à 3 **plumes** (jusqu'à +1 par niveau de Butin), et ce qu'elle tenait au bec |
| Nourriture | toutes les **graines** (blé, betterave, melon, citrouille, fleur-torche, cosse de sarracénie, et les graines des autres mods) |
| Œuf d'apparition | onglet créatif **Steve Party : créatures** : une couleur au hasard |

- Elle **vole d'arbre en arbre** : elle se pose un moment, puis repart vers un autre perchoir à 16 blocs au plus, en montant au-dessus du chemin puis en planant pour redescendre.
- Ses perchoirs préférés : les **barrières**, les **murets**, les **bûches** et le **bois** (écorcés ou non) et les **chaînes**. Sinon la cime des arbres, ou le sol, d'où elle repart vite.
- Elle se pose **sur ce qu'on voit** du bloc : sur le poteau d'une barrière ou d'un muret (en haut du bloc, et non à 1,5 bloc comme leur collision), au centre d'une chaîne, sur le dessus d'une dalle, sur la marche haute d'un escalier.
- Perchée, elle regarde autour d'elle, se lisse les plumes, sautille sur place, agite la queue et lance de temps en temps son cri : **« piou piou piou »**. La nuit, elle dort sur son perchoir, la tête dans les plumes.
- **De temps en temps, un long vol** : elle monte haut et part bien plus loin, 32 à 64 blocs. Si elle a un nid, elle revient ensuite vers lui (plus loin que 32 blocs de son nid, elle rentre toujours par un long vol) ; sans nid, elle s'installe là-bas. Elle ne vole jamais vers des terres non chargées : son vol s'arrête avant, et si les terres devant elle se déchargent en plein vol, elle fait demi-tour pour se poser près d'où elle est.
- Elle **s'envole** quand un joueur s'approche à moins de 6 blocs (2,5 en s'accroupissant ; 3 si elle dort) ou quand on la frappe. Pas si le joueur tient des **graines** : on peut l'approcher pour la nourrir.
- **Les graines l'attirent**, comme le blé une vache : à 10 blocs au plus d'un joueur qui tient des graines (dans une main ou l'autre), elle le regarde et vient à lui par petits sauts bas, se pose à 2 blocs environ de lui (jamais à la place d'une autre pie) et le suit quand il bouge. Les piots aussi : celui d'un nid saute jusqu'à lui (puis rentre au nid ensuite), celui qui marche vient en se dandinant. Graines rangées ou joueur trop loin, elle reprend sa vie. Avec quelque chose au bec, elle le rapporte d'abord au nid.

<img src="media/pie-graines.png" width="560" alt="Des pies et des piots réunis autour d'un joueur qui tient des graines">

- **La nuit, elle dort dans un nid** à 24 blocs au plus, s'il y en a un de libre (le sien d'abord ; une pie par nid, jamais le nid d'une Cagnotte) : au milieu du nid, tournée comme lui, ou, si des pièces s'y empilent, sur le **coin libre du bord**, en diagonale. Elle en repart au matin.
- **Elle ramasse ce qui brille** : le jour, un objet brillant posé **au sol** à 12 blocs au plus (jamais dans l'inventaire d'un joueur), un à la fois, dans son bec, qu'elle rapporte à **son nid** (sans nid : le plus proche, à 32 blocs au plus, qu'elle adopte) et y dépose, même au milieu des feuilles d'une cime (elle y descend d'en haut). Sans nid, elle finit par le lâcher.
- **Nids dans les arbres** : dans ses forêts, de temps en temps, un nid se trouve sur la cime d'un arbre, souvent vide, parfois avec quelques pépites ou pièces ; 1 à 3 pies naissent avec lui et en font leur nid. Il ne pourrit pas avec les feuilles et se casse comme un autre nid.
- Loin de tout joueur (plus de 64 blocs), elle peut disparaître comme un monstre ; une pie **nommée**, qui a **son nid** ou quelque chose au bec reste, et un piot aussi.

### Les petits

<img src="media/pie-poussins.png" width="560" alt="Trois piots de pie (pâle, classique, azuré) dans leur nid">

- **Graines** : nourrie de graines (n'importe lesquelles), une pie sauvage tombe amoureuse comme les animaux. Deux pies amoureuses à 8 blocs au plus se rejoignent (l'une vole se poser à côté de l'autre), même si le joueur garde ses graines en main, et un **piot** naît, de la couleur de l'un des parents, avec leur nid. Les parents se reposent ensuite 5 minutes avant de pouvoir recommencer.
- **Le piot** : une petite boule de duvet, grosse tête, ailes et queue courtes, avec le bec jaune aux coins des oisillons, dans les six couleurs.
- **Avec un nid**, il y reste presque tout le temps : assis dedans (plusieurs piots côte à côte, et à côté d'une pie adulte), endormi la nuit. De temps en temps il saute sur un bloc à 3 blocs au plus du nid, puis revient. Il ne s'envole pas quand on approche.
- **Sans nid**, il marche au sol comme les autres animaux et ne vole presque pas : un petit saut en battant des ailes de temps en temps. S'il passe à 8 blocs d'un nid libre, il en fait le sien.
- Il **grandit** en 20 minutes (des graines le font grandir plus vite) et devient une pie adulte qui garde son nid.

<img src="media/pie-nid-nuit.png" width="560" alt="La nuit, deux pies sauvages endormies : au milieu d'un nid vide, sur le coin d'un nid à pièces">

### Les couleurs

| Couleur | Où, le plus souvent |
|---|---|
| **Classique** : noir et blanc, reflets bleu-vert | partout |
| **Azurée** : calotte noire, corps beige-gris, ailes et queue bleu ciel | forêts de bouleaux, bosquet de cerisiers |
| **Dorée** : bec jaune, reflets bronze et or | forêt fleurie |
| **Rousse** : brun roux, ventre chamois | taïgas |
| **Pâle** : gris clair et blanc cassé, reflets argentés | taïgas enneigées, bosquet |
| **Sombre** : toute noire, reflets violets | forêts de chênes noirs |

Dans sa forêt, près d'une pie sur deux porte sa couleur ; partout, une pie rare porte une autre couleur que la classique. La gardienne de la Cagnotte est toujours classique.
