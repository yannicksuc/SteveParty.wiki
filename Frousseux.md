# Frousseux

Un petit fantôme-bougie des grottes, en cire fondue, une flamme sur la tête. Voleur d'objets brillants, il devient une lampe de compagnie une fois apprivoisé. Nom anglais : **Wickling**.

<img src="media/frousseux-grotte.jpg" width="800" alt="Six Frousseux de couleurs différentes éclairent une grotte de deepslate">

| | |
|---|---|
| Vie | 8 (4 cœurs) |
| Où | grottes de l'Overworld, seul ou à deux, rarement |
| Lumière | 15, 12, 9 ou 6 selon sa flamme |
| Butin | sa bougie, parfois (toujours avec Butin), et ce qu'il a volé |
| Œuf d'apparition | <img src="media/frousseux-icone-oeuf.png" width="32"> onglet créatif **Steve Party : créatures** |

## Apparence

- Un cube de cire ivoire au bord fondu, avec des coulures, et deux mains détachées en manches de kimono. Deux petits yeux noirs.
- **17 couleurs**, une par bougie : la bougie simple et les 16 couleurs de teinture. La flamme et une touche du corps prennent la couleur de sa bougie. Tirée à la naissance : les bougies simples et les teintes sobres sont courantes, les couleurs vives rares.
- Sa flamme ondule et se penche dans le vent de sa course et dans ses virages.

## Dans le monde

- **Apparition** : sous terre dans l'Overworld, au moins 8 blocs sous le niveau de la mer, sans lumière du ciel, dans le noir (lumière des blocs 3 au plus), dans l'air libre. Rare, seul ou à deux.
- **Lumière réelle** : il éclaire la grotte autour de lui. Sa lumière le suit, et disparaît avec lui. Elle empêche aussi un autre Frousseux d'apparaître juste à côté.
- Il flotte près du sol et se promène un peu. Sauvage, il disparaît comme les autres monstres errants quand plus personne n'est près de lui (sauf s'il porte un objet volé).
- **Zone sûre** : les monstres (zombies, squelettes, araignées, creepers…) n'approchent pas à moins de **8 blocs** d'un Frousseux, sauvage ou apprivoisé : ceux qui sont dedans en sortent, ceux qui poursuivent un joueur font demi-tour au bord. Un monstre resté dehors peut encore tirer dedans.

### La flamme montre sa vie

<img src="media/frousseux-flammes.jpg" width="700" alt="Quatre Frousseux, de la braise à la flamme pleine">

*De gauche à droite : braise, basse, haute, pleine.*

| Vie restante | Flamme | Lumière |
|---|---|---|
| plus de 75 % | pleine | 15 |
| plus de 50 % | haute | 12 |
| plus de 25 % | basse | 9 |
| le reste | braise (elle fume un peu) | 6 |

### Il passe à travers les murs

- Il traverse un mur d'au plus **2 blocs pleins d'épaisseur** pour rejoindre la salle d'à côté. Les blocs non pleins (vitres, barreaux, panneaux…) ne comptent pas.
- Il ne s'enfonce jamais dans la roche épaisse et ne suffoque jamais. Pas de dégâts de chute, et on ne peut pas le pousser.

### Timide

<img src="media/frousseux-timide.jpg" width="480" alt="Le même Frousseux, puis regardé : il se cache les yeux">

Un joueur à moins de **24 blocs** qui le regarde droit dans les yeux (pas en spectateur) : il se fige et se cache les yeux avec ses mains. Il repart quand plus personne ne le regarde.

## Voleur

<img src="media/frousseux-vol.jpg" width="440" alt="Un Frousseux emporte un diamant sous lui">

- Un Frousseux **sauvage** vole **un** objet brillant à un joueur en survie qui passe à moins de **2 blocs** : un seul exemplaire d'une pile tirée au hasard, jamais l'armure. L'objet s'envole vers lui en étincelles, il le porte sous lui et s'enfuit en ricanant (6 s). Il ne vole qu'un objet à la fois, au plus une fois toutes les **15 s**.
- **En multijoueur**, s'il y a un **autre joueur** (en survie ou en aventure) à moins de **48 blocs**, il ne garde pas l'objet : il file chez le plus proche, à travers les grottes et les murs fins comme toujours, et **le lui laisse tomber aux pieds** en ricanant, dans une pluie d'étincelles. La victime voit « Le Frousseux file chez *Joueur* avec ton *objet* ! », celui qui le reçoit « Le Frousseux t'apporte un cadeau… ». À toi de courir le récupérer avant lui ! Si ce joueur s'éloigne trop (plus de 64 blocs), se déconnecte ou meurt, il en choisit un autre ; s'il n'y a plus personne, ou s'il n'arrive pas à le rejoindre en 45 s, il garde l'objet et s'enfuit. Seul, il garde toujours l'objet. Il ne vole jamais celui à qui il vient de faire un cadeau.
- **Objets visés** (tag d'objets `steveparty:shiny`, le même que la Pie, modifiable) : lingots, pépites et minerais bruts de fer et d'or, lingot et cuivre brut, diamant, émeraude, lapis-lazuli, redstone, éclat d'améthyste, et les **pièces** de Steve Party. La monnaie choisie dans un Contrôleur de Party ne compte que si elle est dans ce tag.
- **Jamais volé** : un joueur **en feu**, qui tient une **torche** ou une **lanterne** (normale, des âmes ou de redstone pour la torche) dans l'une ou l'autre main (tag `steveparty:frousseux_wards`), ou qui a un **Frousseux à lui**. Ni en créatif ni en spectateur.
- Un voleur ne disparaît plus. Tué, il lâche l'objet ; apprivoisé, il le rend.

## Le toucher

| Attaque | Effet |
|---|---|
| Coup au corps à corps | rien : il s'évapore en fumée et réapparaît 2,5 à 4,5 blocs plus loin, en ricanant |
| Projectile (flèche, trident, boule de neige…) | rien : il le traverse (c'est un fantôme) ; une potion jetée éclate sur lui |
| Charge de vent (touché, ou éclatée à côté de lui) | souffle sa flamme : il s'éteint d'un coup |
| Feu, lave | rien |
| Potions | agissent normalement |
| Noyade, suffocation | rien |

- **Briquet** : clic droit dessus, sa flamme se ravive (étincelles) et il regagne **4 points de vie** (2 cœurs). 1 usure de briquet. Sur un Frousseux apprivoisé en pleine santé : il cherche un partenaire (voir [Bébés](#bébés)).
- **Butin** : sa bougie, de sa couleur, une fois sur trois ; **toujours avec Butin** (Looting).

## Apprivoiser

- **Briquet** sur un Frousseux sauvage : s'il a volé quelque chose, le premier coup le lui fait **rendre** (l'objet revient dans ton inventaire). Ensuite, chaque coup a **une chance sur trois** de l'apprivoiser (cœurs), sinon un peu de fumée. Chaque coup ravive aussi une flamme faible.
- Apprivoisé, il est à toi : il ne vole plus et ne disparaît plus.

## Compagnon

Il suit son propriétaire comme une lampe qui flotte, sans jamais gêner. Il change de place selon la **lumière ambiante** (la sienne n'est pas comptée), après environ **2 s** dans l'autre lumière, en glissant doucement :

| Lumière ambiante | Mode | Où il flotte |
|---|---|---|
| **5 à 15** (endroit éclairé) | éclairé | **devant toi**, un peu sur le côté et sous tes yeux ; il se voit et se clique comme une créature |
| **0 à 3** (grotte, nuit noire) | lampe de mineur | **à ton épaule**, au-dessus et derrière, ou derrière, jamais dans un cône de 38° autour de là où tu regardes, toujours dans l'air libre. **Ton viseur passe à travers lui** : tes clics vont au bloc ou à la créature derrière |
| 4 | il garde son mode | |

<img src="media/frousseux-compagnon-eclaire.jpg" width="560" alt="Mode éclairé : le Frousseux flotte devant son propriétaire, en plein jour"> <img src="media/frousseux-compagnon-sombre.jpg" width="450" alt="Mode lampe de mineur : le Frousseux éclaire la grotte à l'épaule de son propriétaire">

- **Briquet en main** : il vient devant toi, à portée, pour que tu ravives sa flamme.
- **Accroupi main vide** : il reste où il est, pour que tu puisses te tourner vers lui et le cliquer.
- Trop loin derrière (plus de 14 blocs), il réapparaît près de toi ; très loin (plus de 48 blocs, après une téléportation ou un long vol), il reste où il était.
- **Toiles d'araignée** : à moins de **8 blocs** d'un de tes Frousseux, elles ne te ralentissent pas.

### Ta parole (main vide)

Deux états, **un clic chacun** (clic droit main vide, accroupi ou non) : il te suit → un clic, il devient un **bougeoir** ; un clic sur le bougeoir, il se réveille et te suit.

Seul son propriétaire le change en bougeoir, et seul son propriétaire le réveille.

## Bébés

- **Briquet** sur deux Frousseux **apprivoisés** en **pleine santé** (à 8 blocs l'un de l'autre au plus) : chacun s'allume d'amour (cœurs) et ils volent l'un vers l'autre. Ensemble, un **bébé Frousseux** naît de leurs deux flammes.
- Le bébé est **apprivoisé** : son maître est l'un des maîtres des parents (une chance sur deux chacun), sa **couleur** tirée au hasard. Petit et rond (corps de 6 px, mains potelées, petite flamme), il grandit en **20 minutes**.
- Les parents se reposent **5 minutes** avant de pouvoir recommencer ; un Frousseux blessé est d'abord soigné par le briquet.

## Bougeoir de Frousseux

<img src="media/frousseux-bougeoirs.jpg" width="700" alt="Une rangée de bougeoirs de Frousseux endormis sur une étagère de deepslate">

- C'est ton Frousseux **endormi**, devenu un bloc de décoration : il garde tout (couleur, nom, propriétaire, vie), tourné vers qui l'a posé, sa flamme telle qu'elle était.
- **Lumière** : celle de sa flamme, **15, 12, 9 ou 6**.
- **Clic droit main vide** (son propriétaire seulement) : il se réveille, le même Frousseux, et te suit à nouveau. Avec un objet en main, l'objet sert normalement (on peut poser un bloc contre lui).
- **Cassé**, il tombe en objet qui le garde (« Un Frousseux endormi, sa bougie sur la tête ») ; reposé, il revient tel quel. Même cassé en créatif il tombe : un Frousseux n'est jamais perdu.

## Sons

Il vacille, ricane quand il esquive ou vole, a mal, s'éteint ; sa flamme se rallume au briquet et se fait souffler par une charge de vent. Chaque son a son sous-titre.
