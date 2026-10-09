# Fumerolle

Une tortue énorme et lente du Nether, à **trois têtes** au bout de longs cous, qui porte sur le dos une citerne de lave en roche. Elle boit la lave des lacs et s'en sert comme d'une tourelle : de très loin, ses têtes crachent des jets de vapeur brûlante. Nom anglais : **Fumarole**.

<img src="media/fumerolle-souffle.jpg" width="560" alt="Une tête de la Fumerolle crache un jet de vapeur brûlante">

| | |
|---|---|
| Vie | 80 (40 cœurs), armure 10, aucun recul |
| Où | Terres du Nether, deltas de basalte, vallées de sable des âmes : au bord de la lave ou dans la lave elle-même ; rare et seule |
| Feu, lave | insensible ; elle nage dans la lave |
| Butin | 0 à 2 crèmes de magma (une de plus avec Butin), sa selle, et sa lave qui se répand |
| Œuf d'apparition | <img src="media/fumerolle-icone-oeuf.png" width="32"> onglet créatif **Fête de Steve : créatures** |

## Où la trouver

- Dans les **Terres du Nether**, les **deltas de basalte** et les **vallées de sable des âmes**.
- Sur un sol solide **au bord de la lave** (une source à 6 blocs ou moins), ou **dans les lacs et rivières de lave** eux-mêmes.
- Rare, toujours seule.

## Sa citerne

- Elle contient **0 à 27 seaux** de lave. Une Fumerolle sauvage naît **au moins à moitié pleine** (14 à 20 seaux).
- **Un seau vide** sur elle (clic droit) prend 1 seau de lave ; **un seau de lave** en remet 1. Seule la lave entre : un seau d'eau ne fait rien.
- Plus la citerne est pleine, plus ses veines brillent.

### Elle pompe

- Quand sa citerne n'est pas pleine, elle marche (ou nage) jusqu'à la lave, plonge la buse de sa tête du centre et boit : **1 seau par gorgée**.
- **La lave reste** : elle boit sans prendre la source, les lacs ne se vident jamais.
- Au plus une gorgée toutes les 3 s, et 6 par minute.

## Son caractère

- **Neutre** : elle laisse les joueurs tranquilles, même tout près, tant qu'on ne la **provoque** pas : la frapper (projectiles compris), lui **prendre de la lave** au seau quand elle est sauvage, ou **lui monter dessus** quand elle est sauvage. Elle se fâche alors **contre ce joueur seulement**, pour 30 s, et se calme une fois ce temps passé si on s'est éloigné (16 blocs de sa carapace). Les monstres qui la frappent, elle les combat aussi. Son maître et les joueurs à qui ses trois têtes font confiance ne la fâchent jamais.
- **Lente** et lourde : elle marche lentement, se retourne lentement (elle pivote sur place avant de repartir), ses têtes bougent posément ; seuls ses cous qui visent sont vifs.

### Chasseuse du Nether et monture des piglins

- **Chasse** : sauvage et sans piglins sur le dos, elle s'en prend de temps en temps à un monstre du Nether proche (20 blocs) : hoglin, zoglin, cube de magma, arpenteur, ghast (tag `steveparty:fumarole_prey`). Jamais aux joueurs sans provocation.
- **Montée par des piglins** : près d'un bastion (48 blocs), 40 % des Fumerolles naissent avec des piglins assis sur le rebord de leur citerne : un (50 %), deux (35 %) ou trois (15 %), parfois une brute (1 sur 10).
- Montée par des piglins, elle est **hostile d'office** aux joueurs que ses piglins détestent : un piglin épargne qui porte de l'or, une brute personne. Les piglins la mènent vers sa cible.
- **Plus elle porte de piglins, plus elle est dangereuse** :

| Piglins | Marche | Repère les joueurs à | Repos entre deux jets |
|---|---|---|---|
| 0 | normale | (neutre) | 4 à 6 s |
| 1 | +30 % | 16 blocs | 3 à 4,5 s |
| 2 | +60 % | 24 blocs | 2,4 à 3,6 s |
| 3 | +90 % | 32 blocs | 2 à 3 s |

- Elle ne tire jamais sur ses propres cavaliers. Ses piglins tués ou descendus, elle redevient neutre (sauf si on l'a provoquée).

### Le souffle thermique

Chaque tête est une tourelle : elle vise une cible jusqu'à **30 blocs** qu'elle voit.

1. Sauvage, la tête tourne lentement son cou vers sa cible (1 s) et **se verrouille** sur elle : elle la suit.
2. **1,8 s de charge** : l'évent rougeoie, la fumée s'épaissit, des flammes paraissent, le sifflement monte, le cou se ramasse.
3. **Un peu moins d'une demi-seconde avant le tir, la visée se fige** là où était la cible : un pas de côté à ce moment-là, et le jet vous rate.
4. Le cou se détend et le jet de vapeur part en ligne droite vers ce point figé (il ne vous suit pas), épais (1,5 bloc de rayon), et s'arrête au premier bloc plein.

- **Sauvage, une seule tête tire à la fois**, chacune son tour. Les têtes se partagent les ennemis présents (sa cible, celui qui l'a frappée, les joueurs qui l'ont provoquée), ou visent toutes le même. Elles se reposent ensemble 4 à 6 s entre deux jets : trois têtes ne tirent pas plus souvent qu'une.
- **Chaque jet coûte 1 seau.** Citerne vide, une tête ne fait plus qu'une **bouffée** faible : 6 blocs, 1 cœur, sans feu, une petite poussée. Elle part alors pomper si de la lave est proche.

**Les dégâts**

| | |
|---|---|
| Feu | 4 (2 cœurs), sauf à qui est insensible au feu ou sous **Résistance au feu** ; enflamme 4 s |
| Physique | 2 (1 cœur) |
| Recul | très fort, en arrière et un peu vers le haut, quelle que soit l'armure |

- **Armure lourde enchantée** : un joueur qui porte 20 points d'armure et au moins 12 niveaux de **Protection** au total (diamant Protection III complet, netherite Protection IV) ne prend **aucun dégât physique**. Il garde le feu (sauf Résistance au feu) et le recul. La Protection adoucit encore le feu.
- **Bouclier** : un joueur, monté ou non, qui lève son bouclier **vers le jet** est entièrement protégé : ni dégât, ni feu, ni recul. Le jet s'arrête sur le bouclier, et ceux qui sont derrière sont épargnés.
- Le jet épargne toujours les Fumerolles, ses cavaliers, et les joueurs à qui cette tête fait confiance.

## L'apprivoiser

<img src="media/fumerolle-apprivoisee.jpg" width="560" alt="Les trois têtes de la Fumerolle apprivoisée, entourées de cœurs">

1. **Videz sa citerne** avec des seaux vides. Chaque seau pris la fâche contre vous : attendez-vous à ses jets (une crème de magma par tête d'abord les calme). À 0 seau, elle devient **apprivoisable** : elle soupire et ses têtes boudent un instant.
2. **Donnez une crème de magma à chacune de ses trois têtes** : clic droit en **visant la tête**. Les têtes sont loin de la coque : on les atteint jusqu'à 12 blocs.
3. Les trois têtes nourries par **le même joueur** : elle est apprivoisée, ce joueur est son maître (cœurs, les trois têtes se trémoussent).

- **Une tête nourrie fait confiance** à ce joueur : elle ne le vise plus jamais, même si les autres têtes l'attaquent encore. Cela marche aussi avant de vider la citerne, pour calmer les têtes une par une.
- Apprivoisée, prendre sa lave ou la monter ne la fâche plus ; elle ne vise jamais son maître et ne disparaît plus. Une crème de magma la **soigne** (5 cœurs).

## Monter dessus

### Sauvage : le rodéo

Comme un cheval, une Fumerolle sauvage **laisse monter** (clic droit main vide). Après quelques secondes, ses têtes s'agitent et se tournent vers vous, de petites bouffées s'échappent, puis **une tête se retourne et vous asperge** : vous êtes éjecté haut et en arrière, avec 2 s de feu (sauf Résistance au feu). Un bouclier levé vers la tête évite l'éjection et le feu, mais vous descendez quand même. Cela ne l'apprivoise pas, et la fâche contre vous.

### Apprivoisée : la selle

- Son maître ouvre **son écran** (comme celui d'un cheval) en **s'accroupissant** et en cliquant dessus, ou d'un clic main vide tant qu'elle n'a pas de selle : un emplacement de **selle**, et la jauge de lave de sa citerne.
- On peut aussi lui poser la selle d'un clic droit, la selle en main.

### Trois cavaliers

<img src="media/fumerolle-renes.jpg" width="480" alt="Vue du cavalier : les rênes partent de ses mains vers le cou de la tête qu'il tient">

- Sellée, elle porte **jusqu'à trois joueurs**, assis côte à côte sur le **rebord avant** de la citerne (pas dedans). Une selle est dessinée sur chaque place.
- Chaque cavalier tient **une tête** : le premier la tête du centre, le deuxième celle de gauche, le troisième celle de droite. Il la tient par des **rênes** qui vont de ses mains au haut du cou, les bras tendus en avant.
- **Viser et tirer** : la tête suit le regard de son cavalier. **Clic gauche ou clic droit** : elle crache (1 seau, puis 1,5 s de repos ; citerne vide, la bouffée).

### Piloter ensemble

**Les touches de tous les cavaliers s'additionnent.**

| | |
|---|---|
| Touches opposées | elles s'annulent : gauche + droite, pas de virage ; avant + arrière, pas d'avance |
| Un cavalier | vitesse 0,25 (près de trois fois sa marche sauvage) |
| Deux cavaliers d'accord | 0,40 |
| Trois cavaliers d'accord | 0,55 |
| Marche arrière | moitié moins vite |
| Virage | 2,5° par tick par cavalier qui tourne : seule, elle vire lourdement ; à trois, bien plus vite |

### Le saut propulsé

- **Maintenez saut** (n'importe quel cavalier) pour charger, jusqu'à 2 s : ses têtes se tournent vers le bas et fument.
- **Relâchez** : les trois têtes crachent leur vapeur vers le bas comme des propulseurs, et elle bondit très haut (jusqu'à une quinzaine de blocs), avec un élan vers l'avant.
- Coût : **1 seau** de lave, **2** pour une charge presque pleine. Il lui faut le sol ou la lave sous les pattes.
- Ses têtes et sa vapeur amortissent les chutes : elle ne se blesse qu'à partir de 12 blocs de plus que la normale.

### S'agripper aux murs

- **En l'air après un saut**, un clic fait chercher un mur à ses têtes pendant 1,5 s.
- Le mur doit être à 4 blocs ou moins devant la coque. Son sommet doit dépasser d'au moins 2 blocs le point de départ du saut, et d'au plus 10 blocs la tortue. Il faut aussi de la place dessus.
- Elle s'y accroche avec ses têtes et **se hisse sur le rebord**, cavaliers compris. Pour grimper les falaises du Nether.

## Dans la lave

<img src="media/fumerolle-lave.jpg" width="560" alt="La Fumerolle nage dans un lac de lave, la citerne hors de la lave">

- Dans une lave assez profonde, elle **flotte** à 2 blocs de profondeur, la citerne hors de la lave, et **nage**. Debout dans une lave peu profonde, elle s'y enfonce d'un demi-bloc. Sauvage, elle y passe sans détour ; montée, on la pilote aussi en nageant, un peu moins vite.
- En sortant d'un lac, elle **s'ébroue** : la carapace tremble et la lave dégoutte.

## Ses petites manies

- **Désœuvrée** (ni ennemi, ni cavalier, ni pompage) : chaque tête regarde autour d'elle pour son compte ; une tête bâille une bouffée de vapeur. Tout se fait lentement.
- **Montée** : une tête se retourne pour renifler son cavalier.
- **Nourrie** de crème de magma : la tête se trémousse, entourée de cœurs.
- **Refusée** ou après avoir éjecté quelqu'un : la tête boude, baissée et détournée.
- **Citerne bien pleine** : elle ballotte, gargouille et rote une colonne de fumée.

## À sa mort

- Sa lave se répand : jets de lave et grosse fumée. Avec la règle **mobGriefing** active, elle pose une source de lave par tranche de 9 seaux, au plus 3, là où elle meurt (seulement dans l'air ou des blocs remplaçables).
- Elle lâche sa selle et 0 à 2 crèmes de magma.

## Pour vos mini-jeux

Pas de mini-jeu tout fait : ses mécaniques sont des briques. Joutes de souffle et de boucliers dans une arène de lave, courses à trois cavaliers par tortue (il faut s'accorder pour aller vite), escalade de falaises au saut propulsé, défense d'une tourelle à trois têtes…

Les commandes peuvent la régler (`steveparty:fumarole`) :

| Donnée | Effet | Exemple |
|---|---|---|
| `Tank` | seaux dans la citerne (0 à 27) | `/data merge entity @e[type=steveparty:fumarole,limit=1] {Tank:27}` |
| `Tamable` | apprivoisable (citerne déjà vidée) | `{Tamable:1b}` |
| `Tamed` | apprivoisée (avec `Owner`, l'UUID du maître) | `{Tamed:1b}` |
| `Saddle` | sa selle | `{Saddle:{id:"minecraft:saddle",count:1}}` |
| `NoAI` | immobile, sans comportement (pour un décor) | `{NoAI:1b}` |

## Sons

Des sons vanilla, plus graves : grondement de la tortue et crépitement de la citerne, pas lourds, gorgées de lave, gargouillis, sifflement de l'évent, souffle, bouffée, lave qui se répand. Sous-titres en français et en anglais.
