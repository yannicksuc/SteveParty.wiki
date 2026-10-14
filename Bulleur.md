# Bulleur

Le **Bulleur** (Bubbler) est une plaque bleue basse, une grille au milieu, qui souffle sans arrêt de petites bulles. Ce qui monte dessus (un joueur, une créature, un objet lâché) est enfermé dans une **bulle de savon** qui s'élève, puis flotte en attendant qu'on la pilote.

## Obtenir

1 Bulleur ; le seau d'eau est rendu vide.

| | | |
|---|---|---|
| [granulés de plastique](Plastique) | seau d'eau | granulés de plastique |
| granulés de plastique | redstone | granulés de plastique |

Le Bulleur sert aussi à fabriquer la [Bulle d'apparition](Plateau-et-cases#bulle-dapparition) : un bloc de verre posé sur un Bulleur donne 1 Bulle.

## La montée

- **Entrer** : marcher sur le Bulleur (ou y tomber, ou y lâcher un objet). Accroupi, un joueur passe dessus sans être pris. Les créatures trop grosses (plus de 1,5 bloc de large ou 2,6 de haut) passent aussi.
- **Hauteur** : la bulle monte de **2 blocs par niveau** de **signal de redstone** reçu par le Bulleur (signal 1 à 15 : 2 à 30 blocs) ; sans signal, **30 blocs**. Les petites bulles du Bulleur montent exactement jusque-là : elles montrent où la bulle s'arrêtera.
- **En haut**, la bulle **flotte** sur place en se balançant doucement, jusqu'à ce que son passager décide.
- Plusieurs entités qui entrent ensemble se retrouvent dans **une seule grosse bulle**.
- **Dans la colonne du Bulleur** (au-dessus de lui, jusqu'à sa hauteur de vol), la bulle est **incassable au contact** : elle peut monter dans un puits étroit en frottant les murs, frôler une créature ou attendre en haut aussi longtemps qu'il faut. Seuls un coup, un projectile venu de l'extérieur ou la sortie d'un passager l'y éclatent.

## Piloter

- **Propulsion** : maintenir **Saut** charge un souffle, comme la barre de saut d'un cheval ; au relâchement, un souffle d'air propulse la bulle **là où l'on regarde** (en 3D : vers le haut, le bas, les côtés). Pleine charge : une quinzaine de blocs, et vers le haut le souffle porte plus loin (environ 25 blocs à la verticale). On peut recommencer un peu après, n'importe où, pas seulement en haut.
- **Dériver** : ZQSD (WASD) poussent la bulle aussi, mais bien plus lentement, avec de l'inertie.
- Une bulle poussée ou propulsée ne revient plus à sa hauteur : elle flotte librement, l'air la freine peu à peu.
- **Tension** : un souffle seul ne fait jamais éclater la bulle, et un souffle toutes les deux secondes non plus. Mais des souffles enchaînés trop vite la tendent, et chaque souffle sur une bulle tendue risque de l'éclater (dès le 3e souffle rapide, le risque grimpe vite). Quelques secondes de calme la détendent. Ça se voit sans rien lire : la bulle gonfle comme un ballon trop soufflé, son film s'amincit et rosit vers le rouge, elle ondule plus vite et plus serré, tremble après un souffle violent, perd des gouttes et grince de plus en plus aigu ; dans la barre de charge du passager, une zone rouge grignote la barre par la droite, et la charge rougit et pulse quand le prochain souffle devient risqué.

## Sortir, éclater

- **Trop de souffles** : voir la tension, plus haut.
- **Sortir** : s'accroupir fait sortir seul : la bulle rétrécit autour des autres passagers et n'éclate qu'une fois le dernier sorti. Frapper (touche d'attaque) depuis l'intérieur fait éclater la bulle pour tout le monde.
- **Laisse** : une laisse (clic droit, depuis l'extérieur, **jusqu'à 10 blocs** : la bulle visée, même en hauteur) attache la bulle à un joueur, qui la guide depuis le sol : elle flotte au-dessus de sa tête comme un ballon, le suit sans le toucher et ne s'use pas tant qu'elle est tenue. Clic droit main vide pour la détacher ; au-delà de 10 blocs la laisse casse.
- **Ballons** : **2 bulles** tenues en laisse font tomber leur porteur lentement (Chute lente) ; **3 ou plus** l'**emportent dans les airs** (Lévitation, plus forte avec plus de bulles). S'accroupir le fait redescendre doucement.
- **Coups** : frapper une bulle de l'extérieur la **pousse** (dans le sens du coup) avec une chance sur 4 de l'éclater. Avec un outil **Toucher de soie**, elle n'éclate **jamais** : elle est seulement poussée.
- **Projectiles** : une flèche (ou tout autre projectile) venue de l'extérieur l'éclate, **sauf une boule de neige**, qui la pousse dans son sens. Un distributeur qui tire des boules de neige fait un **canon à bulles**. Ce que les passagers tirent ou lancent **depuis l'intérieur** traverse la bulle sans l'éclater ni la pousser (voir [Bulle](#leffet-bulle)).
- **Contact** : hors de la colonne du Bulleur, une bulle qui **touche un bloc** (mur, sol, plafond ; pas l'eau ni les herbes) ou **une créature, un joueur, un bateau, un wagonnet** éclate. Deux bulles qui se touchent fusionnent au lieu d'éclater. Un **animal** (vache, mouton, chat…) qu'elle touche **monte à bord** au lieu de l'éclater, s'il y tient et qu'il reste de la place : elle le transporte avec ses passagers.
- **Elle monte toute seule** : hors de la colonne du Bulleur, quand ses passagers ne font rien pendant **1,5 seconde** (aucune touche, aucun souffle, pas de laisse), la bulle (y compris celle de l'effet Bulle) **monte doucement**, un peu moins d'un bloc par seconde. Une touche ou un souffle l'arrête aussitôt. Une créature à bord ne pilote pas : seule, sa bulle monte.
- **Trop haut** : une bulle qui dépasse **24 blocs au-dessus du sol** sous elle (celle d'un Bulleur : 8 blocs au-dessus de la hauteur où il l'a envoyée, si c'est plus haut), ou qui approche de la limite de construction, **éclate**, et ses passagers **tombent pour de bon**, sans Chute lente : c'est le moment d'avoir un [parachute](#parachute).
- **Immobile** : une bulle d'objet qui **ne bouge plus pendant 15 secondes** hors de la colonne du Bulleur éclate d'elle-même (son léger balancement ne compte pas ; une bulle avec des passagers, elle, monte). Dans ses 3 dernières secondes elle **faiblit** sous les yeux de tous : elle tremble et ondule plus vite, son film pâlit et clignote, des gouttes en tombent, elle grince. La faire bouger annule tout.
- **Mini-jeux** : une bulle qui franchit la limite d'une zone de mini-jeu éclate.
- **Potions** : une potion jetable ou persistante venue de l'extérieur qui éclate sur la bulle ou à moins de 2 blocs l'éclate : ses passagers reçoivent la potion comme tout le monde.
- Le feu, la lave, une explosion l'éclatent aussi.
- **En éclatant** (ou en sortant), les passagers reçoivent **Chute lente** : au moins 3 secondes, plus longtemps s'ils sont haut, assez pour atterrir sans se blesser, quelle que soit la hauteur. Sauf quand elle éclate **trop haut** : là, ils tombent. Dans la bulle, aucune chute ne s'accumule. Un objet retombe tel quel.

## Fusion

Deux bulles **occupées** qui se touchent **fusionnent**, quelle que soit leur origine (Bulleur, effet Bulle d'une boule de neige ou d'une flèche bullée), en une bulle plus grosse qui garde tous les passagers (8 au plus). Sa taille grandit avec le nombre de passagers. Le pilotage est **partagé** : les touches de chacun comptent (moyennées : deux joueurs qui poussent en sens contraires s'annulent, une créature à bord est un poids mort), et un souffle pousse d'autant moins que la bulle est lourde.

## Bulles d'objets

Un objet lâché sur le Bulleur flotte dans une petite bulle, qui monte comme les autres. On la pousse aux coups et aux boules de neige ; elle éclate comme les autres (contact, 15 s immobile ; elle ne monte pas toute seule) et laisse alors tomber l'objet.

## L'effet Bulle

**Bulle** (Bubbled) est un effet de statut : l'entité flotte dans une bulle de savon qui monte de 6 blocs puis flotte sur place ; l'effet dure autant que la bulle. Un joueur sous Bulle **pilote** sa bulle comme celle d'un Bulleur (souffle chargé au Saut, dérive aux touches de déplacement).

- **L'obtenir** : un projectile tiré ou lancé **depuis l'intérieur d'une bulle** par un passager (flèche, trident, boule de neige, œuf, potion...) devient « bullé » : une traînée de petites étincelles irisées le suit. L'entité vivante qu'il touche subit son effet normal (dégâts, feu d'une flèche enflammée, effets d'une potion) **et** reçoit Bulle, **sans limite de durée** : sa bulle tient jusqu'à ce qu'elle éclate.
- **Fin** : une bulle d'effet éclate pour les mêmes raisons qu'une autre (trop haut après être montée toute seule, coup, projectile venu de l'extérieur, bloc, créature, trop de souffles, sortie du passager, limite de zone de mini-jeu) ; l'effet prend fin avec elle et son passager reçoit Chute lente (sauf trop haut). Une créature qui ne la pilote pas monte donc avec elle jusqu'à ce qu'elle éclate. Donné avec une durée (commande), l'effet fait aussi éclater la bulle à sa fin (elle faiblit visiblement dans ses 3 dernières secondes). Elle fusionne avec les autres bulles comme n'importe laquelle ; sortir d'une bulle, quelle qu'elle soit, met fin à l'effet.
- **Immunisés** : les boss (dragon de l'Ender, Wither), les acteurs des cases du plateau et les créatures trop grosses pour une bulle.
- Aucune potion de Bulle pour l'instant.

## Parachute

Le **Parachute** se tient en main (ou dans l'autre main) : en tombant, il **s'ouvre tout seul** après 4 blocs de chute. On descend alors doucement (environ 2,5 blocs par seconde), on se dirige avec les touches de déplacement comme dans n'importe quelle chute, et on ne prend **aucun dégât de chute**.

- **Obtenir** : 1 parachute.

  | | | |
  |---|---|---|
  | laine | laine | laine |
  | ficelle | | ficelle |
  | | ficelle | |

- **En l'air** : clic droit l'ouvre tout de suite, ou le replie (replié à la main, il ne se rouvre pas tout seul avant d'avoir touché le sol).
- **Il se replie** à l'atterrissage, dans l'eau ou la lave, en montant dans un véhicule, quand on le lâche (plus en main), ou quand on plane avec des élytres (les élytres gagnent).
- **Usure** : chaque ouverture l'use d'un point (128 utilisations) ; à sa dernière, il ne s'ouvre plus. Il se répare à l'enclume avec de la laine ou de la ficelle.
- **Sur une créature** : clic droit sur une créature (pas un joueur, pas un boss, pas un pion) lui attache le parachute, **plié sur son dos**. Il s'ouvre quand elle tombe (dès 1,5 bloc de chute), elle descend doucement sans se blesser, et à l'atterrissage le parachute **tombe au sol** comme objet (usé d'un point). Accroupi, main vide, clic droit sur la créature : on le récupère. Si la créature disparaît (tuée, retirée par une case du plateau à la fin de sa séquence…), le parachute tombe.
- **Teinture** : on le teint comme du cuir (établi, avec des colorants) : ses **bandes** prennent la couleur, le blanc reste blanc. La couleur se voit sur l'objet et sur la voile.
- **À voir** : une voile carrée rayée, au-dessus de la tête, quatre cordes de laisse qui descendent jusqu'au milieu de celui qui est pendu dessous. Sa taille suit la largeur de la créature (un poulet, un ravageur). Elle se déplie d'un coup à l'ouverture et se balance doucement. À la première personne, en levant la tête, on voit l'intérieur de la voile.

## À voir

- De l'extérieur, les passagers **flottent** dans la bulle comme en apesanteur : jambes pendantes qui se balancent, bras légèrement écartés qui dérivent, corps qui oscille doucement, chacun à son rythme. La bulle ondule et se balance comme une bulle de savon ; ses bords sont irisés, et son film teinte tout ce qu'elle contient (corps, armure, cape, objets tenus).
- À la première personne, on voit le **film de sa propre bulle** autour de soi, plus discret, comme dans un cube de verre.
- Sons : un « bloup » à l'entrée, un souffle à la propulsion, un petit « pop » à l'éclatement, un bouillonnement discret près du Bulleur.
