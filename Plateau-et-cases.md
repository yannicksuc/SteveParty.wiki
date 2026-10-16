# Plateau et cases

Le plateau se construit avec des cases ; chaque case reçoit des **cartouches** qui lui donnent un rôle et ses destinations.

<img src="media/plateau-vue-ensemble.jpg" width="660">

| Bloc / objet | Rôle | Emplacements |
|---|---|---|
| Tuile (Tile), bord gris | case à un seul rôle, compte comme un pas | 1 cartouche |
| Tuile avancée (Advanced Tile), bord doré | case dont la redstone choisit le rôle, compte comme un pas | 16 cartouches |
| Checkpoint | point de passage, **ne compte pas** comme un pas | 16 cartouches |
| Aiguilleur de cases | pilote la redstone d'autres cases | — (ses cases au Pinceau lieur) |
| Pinceau lieur (Tile Linker Brush) | lie les cases en peignant le chemin, montre le plateau | — |
| Clé à molette (Wrench) | ouvre les cases et l'écran du Contrôleur de Party | — |

## Cases

**Tuile avancée**
- **Obtenir** : 1 tuile avancée, qui garde les cartouches de la grille (1re à gauche, 2e à droite ; celles de la ligne du dessous, facultatives, viennent ensuite).

  | | | |
  |---|---|---|
  | dalle de [plastique](Plastique) jaune | plaque de pression légère (or) | dalle de plastique jaune |
  | cartouche | coffre piégé | cartouche |
- **Utiliser** : 16 cartouches, la puissance redstone choisit l'active (voir plus bas).

**Tuile**
- **Obtenir** : 1 tuile, qui garde la cartouche de la grille telle quelle (couleur, liens, réglages).

  | | | |
  |---|---|---|
  | dalle de [plastique](Plastique) blanche | plaque de pression | dalle de plastique blanche |
  | dalle de plastique blanche | cartouche | dalle de plastique blanche |

  (plaque de pression = n'importe laquelle : bois, pierre, pierre noire polie, légère ou lourde ; tag `steveparty:pressure_plates`)
- **Utiliser** : comme la Tuile avancée, mais une seule cartouche (la redstone n'a donc aucun effet sur elle).

**Checkpoint**
- **Obtenir** : 1 checkpoint.

  | | | |
  |---|---|---|
  | vitre bleu clair | plaque de pression | vitre bleu clair |
  | vitre bleu clair | coffre | vitre bleu clair |

  (plaque de pression = n'importe laquelle, comme la Tuile)
- **Utiliser** : petit cube de verre flottant, lumière 7, sans collision. Un pion le traverse **sans dépenser de pas** : sert à faire des virages, des bifurcations ou des détours gratuits. Son rôle n'est jamais déclenché à l'arrivée (sauf « Stop » et « Boutique », voir plus bas).

**Commun à toutes les cases**
- Ouvrir l'interface : clic droit avec la Clé à molette, ou clic droit avec une cartouche en main.
- Clic droit avec une teinture : colore la cartouche active (1 teinture, rien en créatif ; sans cartouche ou déjà de cette couleur : rien). La couleur suit la cartouche ; un point de passage prend la couleur de la teinture.
- Éponge, éponge mouillée ou pinceau d'archéologie : enlèvent la teinture, la cartouche retrouve sa propre couleur. Rien d'utilisé (le pinceau s'use comme quand il brosse), rien ne se passe sans teinture. Sur une tuile tamponnée, l'éponge mouillée et le pinceau enlèvent d'abord le tampon, la teinture au clic suivant. La Boutique, l'Étoile, la Téléportation, Avancer / Reculer et la case Objet gardent la couleur de leur réglage.
- **Encre luisante** (tuile ou point de passage) : voir [plus bas](#tamponner-une-tuile).
- Casser la case rend ses cartouches (avec Toucher de soie, la tuile les garde : voir [plus bas](#récupérer-une-tuile-avec-ses-cartouches)).
- **Redstone** : sortie comparateur = remplissage de l'inventaire de cartouches.

<img src="media/plateau-interface-case.jpg" width="480" alt="Interface d'une case : grille de cartouches, emplacement actif">

## Poser une tuile

<img src="media/plateau-tuiles-escalier.jpg" width="320" alt="Tuiles en pente sur un escalier, vues de côté, la base comble les marches"> <img src="media/plateau-tuiles-coins.jpg" width="320" alt="Cuvette d'escaliers : tuiles sur les coins intérieurs et extérieurs">

- Orientation : 8 directions (pas de 45°), toujours selon votre regard au moment de la poser.
- Se pose sur presque tout :
  - dalle du bas, neige, tapis : la tuile descend sur leur surface ;
  - escalier : elle suit la pente à 45° en gardant une face carrée, sa base comble les marches ; les tuiles d'un escalier forment une rampe continue ;
  - coin intérieur ou extérieur d'escalier : elle penche en diagonale ;
  - bloc plein, dalle du haut, escalier à l'envers : à plat.
- Les pions se tiennent sur la surface de la tuile. Une tuile en pente se monte et se descend comme un escalier.

## Tailles

<img src="media/plateau-tuiles-tailles.jpg" width="480" alt="Tuiles grande, petite et standard, avec un pion sur une grande tuile"> <img src="media/plateau-tuiles-grandes-pente.jpg" width="340" alt="Grandes tuiles avancées sur un escalier de 2 de large">

| Taille | Surface |
|---|---|
| Standard | 2x2, centrée sur son bloc |
| Petite | 1x1 : l'image couvre exactement le bloc |
| Grande | exactement 2x2 blocs ; rien ne s'y pose, casser l'un de ses blocs casse la tuile |

- **Changer de taille** (même type de tuile, sans perte) : tailleur de pierre : 1 tuile → **2 petites** ; 2 petites (établi) → 1 standard ; 4 standard en carré 2×2 → **1 grande** ; une grande seule → ses 4 standard. Le nom, l'info-bulle et l'icône indiquent la taille (petite : demi-largeur, grande : 2×2 faces).
- La grande tuile s'ancre sur le bloc visé (le plus haut sur une pente) et s'étend vers le bas de la pente, ou vers le côté visé à plat. Elle suit aussi pentes et coins ; un pion se tient en son milieu.
- Une tuile qui contient des cartouches ne peut pas changer de taille à l'établi (le tailleur de pierre, lui, les perd).

### Récupérer une tuile avec ses cartouches

- **Toucher de soie** : une tuile cassée à la pioche enchantée Toucher de soie (Tuile ou Tuile avancée, toute taille) donne **un seul objet** qui garde toutes ses cartouches, chacune dans son emplacement avec ses réglages (couleur, liens, nombre de cases…), son motif tamponné et sa taille. Une grande tuile donne un seul objet, quel que soit le bloc cassé. Sans Toucher de soie, les cartouches tombent au sol.
- **Reposée**, elle retrouve tout, et la redstone choisit sa cartouche active. Ses liens sortants mènent toujours aux cases suivantes, mais les liens des autres tuiles vers son ancienne place sont à refaire (le diagnostic du plateau les signale).
- **Créatif** : Ctrl ou Maj + clic molette sur une tuile en donne une copie avec ses cartouches et son apparence ; posée, cette copie perd ses liens.
- **L'objet** (en main, dans l'inventaire, au sol ou dans un cadre) montre la face de la tuile (pictogramme et couleur de sa cartouche, ou son motif tamponné) ; avec plusieurs cartouches, il les montre tour à tour, une seconde chacune. Info-bulle : « Contient : N cartouches » et la liste (emplacement, nom, réglage principal).

## Tamponner une tuile

<img src="media/plateau-tuiles-tamponnees.jpg" width="660" alt="Tuiles tamponnées : creeper vert, étoile jaune, cœur rose, rouge">

- **Utiliser** : pochoir + teinture (une dans chaque main), ou le [[Marteau à pochoirs|Panneaux-et-pochoirs]] : la tuile prend la couleur de la teinture, motif dessiné dans une teinte plus foncée. 1 teinture (rien en créatif, rien si l'apparence ne change pas).
- **Sans cartouche** : le motif reste sur la tuile.
- **Avec une cartouche** : c'est la cartouche active qui est tamponnée. Elle garde son motif une fois retirée (info-bulle « ✎ Tamponnée » + le motif), et la tuile retrouve alors le sien.
- **Éponge mouillée** ou **pinceau d'archéologie** : efface le tampon.
- **Encre luisante** : un sac d'encre luisante fait briller toute la tuile en pleine lumière (lisible dans le noir, comme le texte d'un panneau ; le remplissage sous une tuile en pente reste éclairé normalement) ; un sac d'encre l'éteint. 1 sac (rien en créatif, rien si rien ne change). L'objet de la tuile la garde (étiquette « Luisante »). Pareil sur un point de passage : tout le cube brille, teinture comprise, et son objet garde l'encre.

## Cartouches

<img src="media/plateau-cartouches.png" width="700">

*Cartouche, Cartouche de départ, Cartouche Stop, Cartouche Boutique, Cartouche Avancer / Reculer, Cartouche Rejouer, Cartouche Téléportation, Cartouche Bonus / Malus, Clé à molette.*

Chaque rôle de case a sa propre couleur par défaut : bleu = on gagne (Bonus), rouge = on perd (Malus), violet clair = case Objet (rien à donner ni à prendre), jaune = étoile, vert émeraude = Boutique, jaune or = Cagnotte, vert pomme et rouge = Avancer et Reculer, bleu ciel = Rejouer, anthracite, vert d'eau et acier = obstacles (Stop, Barrage, Portail à clé), violet = Évènement, orange = Mini-jeu, et chaque créature a sa couleur (Glandouille brun, Mistigri noir, Trichaudron orange, Frousseux crème) ; une Cartouche simple garde la couleur de base de ce qui la tient (blanche sur une tuile, bleue dans un checkpoint) et une case Départ prend la couleur de son joueur. Chaque case porte aussi son pictogramme (visage, flèches et nombre, marchand dans son carton, flèche circulaire, disque barré…), pour rester lisible même sans les couleurs. Les particules et le message d'arrivée reprennent la couleur de la case. Une teinture appliquée sur la cartouche remplace la couleur par défaut (sauf pour Avancer/Reculer, dont la couleur suit toujours le sens).

| Cartouche | Obtenir | Rôle donné à la case | Couleur |
|---|---|---|---|
| Cartouche | 2 redstone + 2 papier + 2 [granulés de plastique](Plastique) (ci-dessous) | aucun : juste des destinations | couleur de base (tuile blanche, checkpoint bleu) |
| Cartouche de départ | Cartouche + teinture vert clair (sans forme) | case de départ d'un pion | couleur du joueur |
| Cartouche Stop | Cartouche + teinture rouge (sans forme) | arrivée forcée du pion qui passe | anthracite #464A5C |
| Cartouche Boutique | [Cartouche Bonus / Malus](#cartouche-bonus--malus) + [bandana](Marchand-en-carton#bandanas) (sans forme) | arrêt boutique : la case fait apparaître son Marchand en carton | vert émeraude #008206 |
| Cartouche Avancer / Reculer | Cartouche + piston (sans forme) | renvoie le pion de 1 à 6 cases en avant ou en arrière | vert pomme #89CB43 / rouge #ED3939 |
| Cartouche Rejouer | Cartouche + répéteur (sans forme) | le joueur rejoue aussitôt | bleu ciel #1FADEF |
| Cartouche Téléportation | Cartouche + perle de l'Ender (sans forme) | envoie le pion sur une autre case Téléportation de son réseau | violet (réseau : violet, vert, orange ou bleu) |
| Cartouche Bonus / Malus | Cartouche + coffre (sans forme) | donne ou prend des objets | bleu #2044C9 (Bonus) / rouge #D1181C (Malus) / gris rosé #D7C2DA (rien) |
| Cartouche Glandouille | Cartouche + [gland](Glandouille#glands) (sans forme) | une tour de Glandouilles pousse le pion en avant ou en arrière (−5 par défaut), une Glandouille tombe par pion rencontré (voir [[Glandouille|Glandouille#sur-le-plateau]]) | brun #6C370F |
| Cartouche Barrage | Cartouche + barreaux de fer (sans forme) | le pion ne passe que si son lancer remplit la condition, sinon il s'arrête ici (voir [Barrage](#barrage)) | vert d'eau #1ADAA1 |
| Cartouche Cagnotte | Cartouche + [Nid de pie](Pie) (sans forme) | les pions qui passent misent, celui qui s'arrête gagne la cagnotte (voir [Cagnotte](#cagnotte)) | jaune or #EDBE04 |
| Cartouche Portail à clé | Cartouche + Clé de portail (sans forme) | des portails ferment des sorties, une Clé de portail les ouvre (voir [Portail à clé](#portail-à-clé)) | acier #5B6C78 |
| Cartouche Arrivée | Cartouche + n'importe quelle bannière (sans forme) | fin du plateau : le pion s'y arrête et la partie file vers sa fin (voir [Case Arrivée](#case-arrivée)) | gris #545454 |
| Cartouche Évènement | Cartouche + horloge (sans forme) | un temps mort : les Antennes de Party réglées sur Évènement le captent, les joueurs sortent par ses tuyaux, puis tout le monde revient (voir [Case Évènement](#case-évènement)) | violet #7B37DC |
| Cartouche Mini-jeu | Cartouche + carte de Party Mini-jeu (sans forme) | un mini-jeu juste après le tour : 1 vs 1, 1 vs tous, chacun pour soi, équipes, ou au choix du joueur (voir [Case Mini-jeu](#case-mini-jeu)) | orange #F06D1E |
| Cartouche Trichaudron | Cartouche Bonus / Malus + seau de lave (sans forme, le seau est rendu) | le [Trichaudron](Trichaudron) sort une tête par lot pris dans ses coffres liés, le joueur en frappe une (voir [Case Trichaudron](#case-trichaudron)) | croûte de magma #64200C |

Recette de la Cartouche (`RR` / `LL` / `PP`) → 1 :

<img src="media/plateau-recette-cartouche.png" width="336" alt="Recette de la Cartouche : 2 redstone, 2 papier, 2 granulés de plastique">

L'info-bulle de chaque cartouche explique ce qu'est une cartouche, ce que fait celle-ci et comment s'en servir.

**Programmer une cartouche.** Chaque cartouche a son menu : clic droit dans le vide (accroupi ou non) avec la cartouche en main, ou dans l'interface de sa tuile, à droite des emplacements (de même dans la [Tirelire](Deroulement-d-une-partie#tirelire) et la [Looting Box](Objets-divers#boîte-à-butin-looting-box) ; sur une Tuile avancée, clic droit sur une cartouche de la grille pour afficher le sien ; clic gauche la prend toujours). Le menu a la forme de la cartouche : son étiquette en haut, ses réglages numérotés dessous, liés aux contacts dorés par des pistes où passe le courant. Sur une tuile à plusieurs cartouches, l'étiquette montre la puissance de redstone qui choisit celle-ci (0 à 15).

| Cartouche | Réglages du menu |
|---|---|
| Téléportation | réseau, arrivée, effet de la case suivante, choix parmi plusieurs cases |
| Avancer / Reculer | sens et nombre de cases |
| Boutique | offres (un petit étal : clic pour ouvrir l'étal de la cartouche), déguisement du marchand (à côté du petit étal), achats par arrêt, coffres liés |
| Inventaire | objets donnés ou pris (molette pour la quantité), coffre lié, mode |
| Barrage | condition (total, double, triple), comparaison, valeur, mode (passage, barrière), ouverture (pour tous, par pion) |
| Cagnotte | son nid de pie, mise, base (depuis le stockage), plafond |
| Portail à clé | chaque sortie libre ou verrouillée, options sans clé, manches où il reste ouvert |
| Trichaudron | jusqu'à 5 lots à prendre dans les coffres (un objet par case, molette pour la quantité ; aucun : les 5 premiers trouvés), **Lots gagnés** (Consommés / Permanents), le choix (À l'aveugle / Vrai choix), coffres liés |
| Stop, Rejouer, Simple, Départ | description et couleur ; la dernière pastille (« Couleur de base ») enlève la teinture : la couleur propre de la cartouche, sinon celle de ce qui la tient |

Accroupi + molette et les teintures sur la case marchent toujours.

**Destinations (toutes les cartouches)**
- **Utiliser** : cartouche en main droite, clic droit sur n'importe quel bloc, le sol compris = ajoute la destination ; re-clic = la retire. Sur une case, accroupi (un clic simple l'ouvre). Un clic = une seule bascule, même bouton maintenu. Clic droit dans le vide (accroupi ou non) : son menu. Tout se passe dans une seule dimension.
- L'info-bulle liste les destinations. Seules les destinations qui sont des cases servent au déplacement.
- **Astuces** : une destination = chemin tout tracé ; plusieurs = bifurcation (le joueur choisit) ; aucune = cul-de-sac, le pion s'arrête.

### Cartouche de départ

<img src="media/plateau-case-depart.jpg" width="320">

- **Utiliser** :
  - Un [[pion|Pions]] posé dessus s'y **lie** : il flotte (± 0,2 bloc), regarde le joueur le plus proche (6 blocs), la case prend la couleur du nom du pion.
  - Clic droit main vide : vous devenez propriétaire de la case et du pion lié ; re-clic = plus de propriétaire.
  - Taper le pion lié (ou le pousser) le délie ; il ne se lie pas pendant 3 s.
  - Teinture sur la case : recolore le pion lié (et la case).
- **Affichage** : au milieu du socle, à l'avant, une petite **statue du joueur** de la case, assise (une pose par case), à l'écart du pion qui se tient au milieu de la case, et devant elle un **chevalet de lettres** façon jeu de mots : « Départ 2 · LordFinn », le numéro de la case parmi les départs liés au Contrôleur de Party (sans numéro si elle n'est liée à aucun). Sans joueur : Steve et « Départ libre ». Le nom reste affiché quand le joueur est absent ; il se lit jusqu'à 24 blocs.
- **Astuces** : le Contrôleur de Party ne prend **que** les pions liés à une case de départ, et seulement les cases de départ **liées à lui au [Pinceau](#lier-les-cases)** (une par joueur : un seul pion par départ). Un pion un peu à côté de sa case (poussé, à moins de 2,5 blocs) joue quand même et y est replacé au lancement. Un pion tué, ramassé ou supprimé est oublié par sa case (un autre pion peut s'y lier) et retiré de la partie en cours : jamais de joueur fantôme. Une case de départ ne fait pas partie de la boucle : ses liens partent d'elle, aucun lien ne mène vers elle (voir [[Déroulement d'une partie|Deroulement-d-une-partie]]).

### Cartouche Stop
- Sa tuile devient une **case Stop**, anthracite, marquée d'un disque barré « sens interdit » sur son biseau arrondi, à toutes les tailles. Une teinture change sa couleur ; un tampon le remplace.
- **Utiliser** : un pion qui l'atteint y **termine son déplacement**, qu'il lui reste des pas ou non ; les pas restants sont perdus. C'est une arrivée forcée : l'arrivée Stop se joue (message « ✋ Stop ! … doit s'arrêter ici », niveau 10 de l'aiguilleur) et le tour continue.
- Marche aussi sur un Checkpoint : le déplacement s'y termine.

### Cartouche Boutique

Transforme une case en arrêt boutique, tenu par un [[Marchand en carton|Marchand-en-carton]] que la case fait apparaître.

- **Obtenir** : Cartouche Bonus / Malus + **bandana** (sans forme, n'importe quelle couleur). Le bandana ne s'obtient qu'en le volant à un Marchand en carton, qui naît d'un Bloc de villageois : REI montre ces étapes.

- **Dans un Checkpoint** (il devient un cristal jaune) : tout pion qui passe s'arrête. Le checkpoint ne compte toujours pas comme une case.
- **Dans une Tuile** : la boutique ne s'ouvre que si un pion y **termine** son déplacement. La case Boutique montre le Marchand en carton qui sort la tête de son carton ouvert (bandana, sourcil, yeux et nez au-dessus du bord, ruban adhésif sur le devant, rabats ouverts), dans le jaune de sa cartouche ; sur une petite case, une tête plus petite au-dessus du carton.
- **Le marchand** : un Marchand en carton **hologramme** surgit (règle des créatures de case : invulnérable, inerte, jamais sauvegardé ; seul le joueur du pion peut le cliquer) sur le [Bulle d'apparition](#bulle-dapparition) de la case (sens, hauteur, « toujours visible » compris), sinon **2 blocs à droite du pion**, tourné vers lui. Il disparaît dans un nuage à la fin de l'arrêt.
- **L'étal** : si un vrai [Étal du marchand](Boutiques#étal-du-marchand-trading-stall) se trouve juste devant lui, ses offres s'affichent dessus le temps de l'arrêt (son contenu n'est pas touché). Sinon il apporte le sien, dessiné avec lui (pas un bloc : on le traverse, il part avec lui), les objets vendus posés dessus.
- **Ouvrir la boutique** : rien ne s'ouvre tout seul. Le marchand brille et scintille pour tout le monde ; le joueur du pion fait **clic droit sur le marchand** (ou sur le vrai étal devant lui), ou clique **« [Ouvrir la boutique] »** dans le tchat (où qu'il soit, tant que l'arrêt dure ; ce lien n'est qu'à lui). En attendant, sa barre d'action montre « Boutique : clique sur le marchand (45 s) ». Pendant une partie, le tour attend la fin des achats ; les autres joueurs voient « … fait ses achats… ».
<img src="media/plateau-boutique-ecran.png" width="550" alt="Écran de la boutique : offres en cartes à gauche, sacs d'achats et compte à rebours sur le comptoir, « Ne rien acheter »">

- **L'écran** : un carton sous un auvent vert et blanc, le nom du marchand sur une pancarte. À gauche, les offres en cartes (prix → objet) : la carte choisie est verte et enfoncée, un prix qu'on n'a pas sur soi est en rouge, une offre épuisée est grisée et barrée d'une croix rouge. À droite, sur le comptoir : un sac par achat permis (rempli quand il est fait) et la barre du temps qui reste (verte, puis dorée, puis rouge) ; dessous, les deux cases de paiement et le résultat (l'offre choisie y apparaît en transparence tant qu'elles sont vides), puis l'inventaire.
- **Offres** : le menu de la cartouche montre un **petit étal** (l'auvent, les objets vendus au-dessus, les prix dessous, le stock sur chaque flèche) ; un clic ouvre **l'étal de la cartouche**, le même écran que l'[Étal du marchand](Boutiques#étal-du-marchand-trading-stall) : jusqu'à **9 offres**, une par colonne, l'objet vendu au-dessus de l'auvent, son prix et un 2e prix facultatif dessous (molette : les quantités, jusqu'à une pile de l'objet ; un power-up ou un dé sans prix se vend à son prix de base en pièces, affiché en transparence dans la case de prix vide). Les objets posés sont des copies : rien n'est pris dans l'inventaire. Le prix doit correspondre exactement, comme à un étal. Sur la flèche de chaque colonne, le **stock** : combien de ventes le stockage peut encore faire (rouge à 0, « ∞ » avec le stockage infini du Contrôleur de Party). Sans coffre lié, la boutique, son marchand et sa case utilisent le Contrôleur de Party du plateau pendant la partie (le stock l'affiche dès la construction). Le bouton ◀ ramène au menu.
- **Stock et caisse** : chaque vente est prise dans les **coffres liés** à la cartouche (au [Pinceau lieur](#lier-les-cases) ou en cliquant un coffre avec la cartouche), sinon dans le **stockage** du Contrôleur de Party de la partie. Les paiements vont au stockage (hors partie : dans les coffres liés). Une offre dont l'objet manque est **épuisée** (grisée).
- **Déguisement** : à droite du petit étal, la case **Déguisement** choisit le bloc dans lequel se cache le marchand : clic avec un bloc pris dans l'inventaire (une copie : rien n'est pris), clic droit (ou clic à vide) pour revenir à la **boîte par défaut** (une ruche, montrée en grisé). Seuls les blocs qui ont l'air d'un bloc sont acceptés (pas un objet, ni un bloc invisible, ni un coffre). Le marchand de la case le porte, celui qui vit sur sa [Bulle d'apparition](#bulle-dapparition) « toujours visible » aussi, et change de boîte aussitôt qu'on le change. L'infobulle de la cartouche nomme le bloc choisi. En main, le menu montre l'inventaire pour y prendre le bloc.
- **Achats** : jusqu'à N objets (**1** par défaut ; accroupi + molette avec la cartouche en main, de **1 à 9** ; c'est la cartouche qui fixe ce nombre). Bouton « Ne rien acheter » (« J'ai fini », vert, après un achat) sous les offres. **Fermer l'écran ne termine rien** : les achats faits comptent toujours, on le rouvre tant que le temps n'est pas écoulé.
- **Jamais bloqué** : sans choix, la boutique ferme au bout de **60 s** (règle de jeu `stevepartyShopStopSeconds`, 5 à 600) ; si le joueur se déconnecte, meurt ou change de monde, le pion repart.
- **Infos de la case** : le nombre d'achats, puis chaque offre avec l'icône de sa vraie monnaie (« 10 → Clé de portail », « épuisée »), les objets vendus tournant au-dessus.
- Sans offre réglée (« Aucune offre »), ou pour un pion sans propriétaire connecté, le pion passe simplement. Le [diagnostic du plateau](#vue-du-plateau-et-diagnostic) signale les cases boutique sans offre.

### Case Avancer / Reculer

<img src="media/plateau-cases-avancer-reculer.jpg" width="400" alt="Faces vertes « 1 ⏩ », « 2 ⏩ »… et rose-magenta « ⏪ 1 », « ⏪ 2 »…"> <img src="media/plateau-recette-cartouche-avancer-reculer.png" width="282" alt="Cartouche + piston : Cartouche Avancer / Reculer">

- **Obtenir** : Cartouche + piston (sans forme).
- **Utiliser** : le pion qui **termine** son déplacement sur la tuile repart de **1 à 6** cases : en avant (face verte, « 3 ⏩ ») ou en arrière (face rose-magenta, « ⏪ 2 »). **Accroupi + molette**, cartouche en main principale : règle le nombre de cases et le sens. Ne fonctionne que pendant une partie.
- **En avant** : le pion suit les liens comme un déplacement normal : son propriétaire choisit aux embranchements, une case Stop termine le déplacement, une impasse aussi.
- **En arrière** : il reprend le chemin par lequel il est venu (les 32 dernières cases), puis au-delà remonte les liens (vers la case départ quand plusieurs cases y mènent) ; il s'arrête sur une case départ ou quand plus rien n'y mène. Les checkpoints sont traversés sans s'y arrêter. En avant comme en arrière, une case Stop **termine** ce déplacement supplémentaire ; un checkpoint Boutique le met en pause le temps des achats.
- **Le [Pétaroule](Petaroule)** met en scène ce déplacement. C'est un **hologramme** (règle des créatures de case : invulnérable, inerte, on ne peut pas le viser, jamais sauvegardé) qui sort de la [Bulle d'apparition](#bulle-dapparition) de la case (sens, hauteur, « toujours visible » compris), sinon du chemin lui-même :
  - **En avant** : il arrive en roulant **derrière** le pion, sa mèche siffle et crépite, il tremble de plus en plus… **BOUM** : grosse explosion de dessin animé (éclair, anneau de fumée, étincelles). Le pion est **propulsé** et saute de case en case jusqu'à son arrivée.
  - **En arrière** : il arrive **devant** le pion sur le chemin, rugit, **fonce** sur lui et le percute (bonk, petite explosion, étoiles). Le pion est **projeté en arrière** de case en case, toujours tourné vers le choc.
  - L'explosion le consume : il disparaît. Elle ne fait **aucun dégât** et ne casse **aucun bloc** : ce ne sont que des particules et des sons.
- Les cases traversées font leur petit « pop » ; la case d'arrivée fait son propre effet (Bonus, objet, boutique…) et le tour s'y termine.
- **Pas d'enchaînement** : un pion qui arrive ainsi sur une autre case Avancer / Reculer s'y arrête simplement.
- S'il ne peut pas reculer du tout : « ⏪ … ne peut pas reculer plus loin ».

### Case Rejouer

<img src="media/plateau-recette-cartouche-rejouer.png" width="282" alt="Cartouche + répéteur : Cartouche Rejouer">

- **Obtenir** : *Cartouche Rejouer* = Cartouche + répéteur (sans forme).
- Sa tuile montre une flèche circulaire dessinée à la main (↻, trait épais) sur le biseau arrondi, cyan (teignable). L'icône de la cartouche est un dé qui roule.
- **Utiliser** : quand un pion **termine** son déplacement sur cette case pendant le tour de son joueur, ce joueur **rejoue aussitôt** : arpège joyeux, spirale autour du pion, « 🎲 … rejoue ! » pour tous les joueurs de la partie, et l'interface de Party affiche « Rejoue ! ».
- Le dé dépensé (dé Power-up) revient dans l'inventaire, repris dans le stockage de la partie où il était allé (sauf en créatif) ; un dé ordinaire revient déjà tout seul : on relance avec n'importe quel dé, forgé compris.
- Ce tour en plus n'en donne pas d'autre : une case Rejouer atteinte pendant ce tour ne fait rien de plus (« … a déjà rejoué : pas de tour en plus »). Ensuite, l'ordre des tours reprend normalement.

### Case Téléportation

<img src="media/plateau-recette-cartouche-teleportation.png" width="282" alt="Cartouche + perle de l'Ender : Cartouche Téléportation">

- **Obtenir** : *Cartouche Téléportation* = Cartouche + perle de l'Ender (sans forme). La case Téléportation affiche un portail animé façon portail du Nether, dans la couleur de son réseau (violet par défaut, vert, orange ou bleu) ; l'icône de sa cartouche porte le même portail.
- **Réseau de couleur** : chaque case Téléportation appartient à un réseau : **violet** (par défaut), **vert**, **orange** ou **bleu** ; le portail, l'icône de sa cartouche et ses étincelles prennent cette couleur.
- **Utiliser** : un pion qui **termine son déplacement** sur une case Téléportation est envoyé sur une **autre case Téléportation de la même couleur** du même plateau (liée par des chemins), au hasard ou à tour de rôle. Il tourne sur lui-même, rétrécit dans une spirale d'étincelles et réapparaît dans un « pop » ; tous lisent « 🌀 … est téléporté ! ». Passer sur la case ne fait rien. Un pion n'est jamais téléporté deux fois de suite.
- Une case **seule de sa couleur** n'envoie personne ; le diagnostic du plateau le signale.
- **Liens TP au pinceau** : en peignant au [pinceau](#pinceau-lieur) depuis une case Téléportation vers une case sans lien, deux boutons s'affichent : **TP** (perle de l'Ender) ou **Lien** (un chemin). Un lien TP envoie le pion sur cette case, de n'importe quel type, même sur un plateau qu'aucun chemin ne rejoint ; une case qui a des liens TP n'envoie que vers eux, plus vers son réseau. Repeindre le lien l'efface ; il s'annule comme les autres.
- **Réglages** (dans le [menu de la cartouche](#cartouches)) : clic droit sur la case main vide (son interface s'ouvre avec le menu), ou clic droit dans le vide avec la cartouche en main :
  - le réseau (4 boutons de couleur) ;
  - à l'arrivée : **rester** sur la case Téléportation, ou **avancer d'une case** (à un embranchement, le joueur choisit son chemin) ;
  - si la case suivante déclenche alors son effet ;
  - au hasard / à tour de rôle quand le réseau a plusieurs cases.
- **Teinture** sur la case (non consommée) : violet ou magenta, vert ou vert clair, orange, bleu, bleu clair ou cyan change aussi son réseau.

### Cartouche Bonus / Malus

- **Utiliser** :
  - **Coffres** : elle retient jusqu'à **8 coffres**, dans l'ordre. Clic droit sur un coffre (tout bloc à inventaire, une main ou l'autre) pour l'ajouter ou le retirer, sans l'ouvrir. Clic sur tout autre bloc, ou accroupi + clic sur une case, pour en faire une destination ; un clic simple sur une case ouvre toujours son interface.
  - Les cases prennent les objets dans le premier coffre qui les a et rangent dans le premier qui a de la place ; le stockage du [Contrôleur de Party](Deroulement-d-une-partie) paie dans cet ordre. Un coffre absent ou dans un chunk non chargé est sauté.
  - **Sans coffre lié**, pendant une partie, la case puise dans le **stockage du Contrôleur de Party** de la partie (son inventaire, puis ses coffres liés) et y range ce qu'elle prend : inutile de poser un coffre par case. Le panneau de la case affiche « Stockage du Contrôleur de Party ». Hors partie, sans coffre, elle ne donne rien : rien n'est jamais créé.
  - Clic droit dans le vide (l'une ou l'autre main) : son [menu](#cartouches), en deux blocs.
    - **01 Objets donnés / pris** : 9 emplacements « fantômes » (copies, rien n'est consommé). Pose un objet de ton inventaire dans une case : il y est copié et la case est **choisie** (remplie de sa couleur, comme le bouton Donne / Prend choisi) ; clic sur une case pleine (main vide) pour la choisir, clic droit pour la vider. À droite, la case choisie se règle : **Donne** (bleu, comme une case Bonus) / **Prend** (rouge, comme une case Malus), **− quantité +** (Maj : ±10), de 1 à une pile de l'objet (64, 16 pour les perles, 1 pour un outil…), son nom et la **poubelle** qui vide la case. La molette sur une case ou sur la quantité la change aussi. Chaque case pleine est encadrée comme ces boutons : en bleu si elle donne, en rouge si elle prend.
    - **02 Stockages** : les coffres avec leur numéro, un bouton pour avancer un coffre dans l'ordre et une croix pour le retirer ; le (i) du titre rappelle l'ordre ; sans stockage, la ligne « Lier : /steveparty links » explique comment en lier (clic : l'aide dans le chat).
  - Mode de sélection : **au hasard** (défaut) · **tous** · **cycle** (un objet après l'autre, mémorisé par case).
- **Effet** quand un pion **finit** son déplacement dessus, pour le propriétaire du pion :
  - objet positif : pris dans les coffres et donné au joueur (le trop-plein tombe à ses pieds) ;
  - objet négatif : pris au joueur et rangé dans les coffres (ce qui ne rentre pas reste au joueur).
- **Couleur automatique** (d'après le 1er emplacement) : positif = bleu #2044C9 (Bonus), négatif = rouge #D1181C (Malus), vide = gris rosé #D7C2DA.

  <img src="media/plateau-couleurs-cases.jpg" width="480" alt="Raccourci de tuiles rouges (Cartouche Bonus / Malus négatives) au milieu d'une boucle">
- **Astuces** : bleu = case « bonne », rouge = « mauvaise », orange = neutre. Ces couleurs forment les équipes des mini-jeux (voir [[Déroulement d'une partie|Deroulement-d-une-partie]]).

### Barrage

<img src="media/plateau-obstacle-seuil.png" width="480" alt="Un pion arrêté sur un obstacle « 7 ou plus » après un lancer de 3">

- **Obtenir** : *Cartouche Barrage* = Cartouche + barreaux de fer (sans forme). Sa case est bleu acier et montre une barrière rayée ; sa condition (« 7 ou plus », « DOUBLE »…) est dans le [panneau de la case](#voir-les-infos-du-plateau), aussi sur un Checkpoint.
- **Utiliser** : un mur sur le chemin. Un pion qui **arrive** sur la case pendant son déplacement, avec des pas restants, ne passe que si **le lancer de ce déplacement** remplit la condition : le total des dés, modules et bonus compris (ce n'est pas le nombre de pas restants). Sinon il **s'arrête ici** : ses pas restants sont perdus, son de choc, barrière, « ⛔ … est arrêté par l'obstacle (7 ou plus, lancer de 3) », et il atterrit sur la case (aussi sur un Checkpoint). S'il passe : carillon et il continue.
- C'est un mur : sur une Tuile aussi, le test se fait **au passage** (exception à la règle « une Tuile agit à l'arrivée »). Un pion dont le lancer se termine pile sur l'obstacle s'y arrête sans test.
- **Au tour suivant**, le pion bloqué repart normalement, sans retester l'obstacle où il se trouve (mode **Passage**, par défaut).
- **Mode Barrière** : l'obstacle se franchit **une fois**. Un pion qui ne l'a pas encore franchi est testé en passant **ou en s'arrêtant pile dessus**. Réussi : « ✔ … franchit la barrière » et il continue. Raté : il s'arrête dessus, pas restants perdus. À chacun de ses tours suivants, son lancer (dés, modules et bonus compris) est un nouvel essai, annoncé au début du tour (« Barrière : … doit faire ≥ 7 pour passer ») : réussi, il avance avec ce lancer ; raté, « tour passé », il reste devant. Un lancer qui n'avance pas (pièces, échange, recul) n'est pas un essai.
- **Ouverture** (mode Barrière) : **Pour tous** (par défaut) : le premier pion qui réussit l'ouvre pour tout le monde jusqu'à la fin de la partie, la marque de barrière au-dessus de la case disparaît et le panneau affiche « Barrière : Ouverte ». **Par pion** : chaque pion doit la franchir une fois ; le panneau affiche combien l'ont franchie (« 2/4 »), le Casque d'explorateur dit qui. Une nouvelle partie referme toutes les barrières ; leur état est sauvegardé avec la partie.
- Un pion qui recule (case Reculer, module Inversé) n'est jamais arrêté. Le module de dé **Passe-partout** n'ouvre pas les obstacles (il ignore seulement les cases Stop).
- **Réglages** : la **Condition** (**Total** du lancer, **Double** : deux dés montrent le même nombre, **Triple** : trois dés), la comparaison du total (≥ par défaut, ≤, >, <, =) et la valeur (1 à 30, 7 par défaut) ; le **Mode** (**Passage** (à chaque passage) / **Barrière**) ; l'**Ouverture** (mode Barrière : **Pour tous** / **Par pion**). Un lancer à un seul dé ne fait jamais de double.
- **Aiguilleur** : niveau 15 quand un pion franchit l'obstacle, rien quand il est arrêté.
- `/move_token <nom> <n>` compte comme un lancer d'un dé montrant n.

### Cagnotte

<img src="media/plateau-pot-commun-infos.png" width="480" alt="Une case Cagnotte visée : « Cagnotte 14 », « −1 au passage », les objets du nid qui tournent autour">

- **Obtenir** : *Cartouche Cagnotte* = Cartouche + [Nid de pie](Pie) (sans forme). Sa case est couleur paille et montre un nid plein de pièces ; le [panneau de la case](#voir-les-infos-du-plateau) dit ce que contient la cagnotte et la mise, les autres objets de son nid tournent autour ; sans nid lié, « Aucun nid de pie ».
- **La cagnotte, c'est son nid** : la cartouche se lie à un [Nid de pie](Pie) (clic sur le nid avec la cartouche en main, ou au [Pinceau](#pinceau-lieur) depuis la case ; recliquer le délie). La cagnotte, ce sont les **pièces dans ce nid**, de vrais objets : la cartouche n'en garde aucune. Sans nid lié, la case ne fait rien (« Cette cagnotte n'a pas de nid de pie ») ; un nid posé à côté n'est pas lié pour autant. Pinceau en main, viser une case Cagnotte sans nid montre un **nid fantôme** à côté d'elle, relié à la case en pointillés gris : là où en poser un. Vers une Bulle d'apparition, la cartouche refuse : « Cette cartouche se lie à un nid de pie ».
- **Utiliser** : chaque pion qui **passe** sur la case met une **mise** dans le nid (1 pièce par défaut) ; si son joueur en a moins, il donne tout ce qu'il a, sans dette. Le pion qui **s'arrête** sur la case **remporte tout le nid** (pièces et objets brillants), avec une petite fanfare ; la cagnotte repart de sa base.
- Les mises sont des **pièces** (la pièce de la partie de la case ; hors partie, la pièce du mod) ; les objets brillants mis dans le nid reviennent aussi au gagnant. Les pièces volées par un Piège ne passent jamais par une cagnotte.
- **Réglages** : le **Nid** (icône du nid, ses coordonnées, ou « Aucun » en rouge), puis un compteur par nombre, deux par ligne : **Mise** (0 à 100), **Base** = pièces que le nid reçoit du **stockage de la case** (les coffres d'une Cartouche Bonus / Malus de la même tuile, sinon le **stockage** du [Contrôleur de Party](Deroulement-d-une-partie) de la partie en cours) quand il sert pour la première fois et juste après chaque gain (0 par défaut ; rien n'est créé : un stockage qui en manque donne ce qu'il a ; sans stockage, rien), **Max** = plafond (0 : aucun ; le nid n'en prend pas plus). Survoler le nom d'un réglage l'explique.
- **Fin de partie** : les pièces du nid retournent au stockage de la case (ses coffres, sinon le stockage du Contrôleur de Party) ; ce qui n'y tient pas reste dans le nid. Les objets brillants restent dans le nid.
- Plusieurs cagnottes sur le plateau sont indépendantes, chacune avec son nid. Sur un Checkpoint, personne ne s'arrête : la cagnotte grandit sans jamais être gagnée (mettez-la sur une tuile).
- **La pie** : elle vient vivre sur le nid lié, va chercher les mises (une pièce au bec) et apporte la cagnotte au gagnant. Chaque objet du nid y fait une pièce de plus sur la pile ; des pièces ou objets brillants mis dans le nid (à la main, par un entonnoir) sont à la cagnotte, et le gagnant vide le nid. Délié, le nid redevient un nid ordinaire et garde ce qu'il contient.

### Portail à clé

<img src="media/plateau-portail-a-cle.png" width="400" alt="Un portail turquoise sur la sortie d'une case Portail à clé"> <img src="media/plateau-portail-a-cle-choix.png" width="400" alt="« Un portail arrête Rouge » : Utiliser la Clé de portail / Garder la clé">

- **Obtenir** : *Cartouche Portail à clé* = Cartouche + Clé de portail (sans forme). *Clé de portail* = lingot d'or + éclat d'améthyste (sans forme) ; elle se trouve aussi en boutique, en récompense de mini-jeu, dans une cagnotte, sur une case Inventaire, comme n'importe quel objet.
- Sa case est turquoise (une clé dans un portail). Sur chaque **sortie verrouillée** (vers une destination de la cartouche), un **portail** se dresse au bord de la case : un cadre et un voile qui ondule, dans la couleur de la cartouche (une teinture la change). Marche dans une Tuile comme dans un Checkpoint.
- **Utiliser** : un pion qui quitte la case par une sortie verrouillée, portail fermé, a besoin d'une **Clé de portail** (ou d'un objet du tag `steveparty:gate_keys`, qu'un datapack peut compléter) :
  - **à un embranchement**, les flèches montrent tous les chemins ; choisir le chemin verrouillé affiche « Ce portail demande une Clé de portail » et un choix ; sans clé, ce chemin est refusé (« Prendre un autre chemin ») ;
  - **si le seul chemin est verrouillé**, le pion s'arrête devant le portail et son joueur choisit ;
  - **avec une clé** : « Utiliser la Clé de portail » (consommée : elle va au stockage de la partie ; le portail s'ouvre en son et en particules, le pion continue avec ses pas restants) ou « Garder la clé » (comme sans clé) ;
  - **sans clé** : « Attendre sur place » (pas restants perdus, toujours proposé), « Refaire le déplacement » (le pion revient sur sa case de départ du tour et refait son déplacement avec le même lancer, ce qui permet de prendre un autre chemin ; une fois par déplacement), « Retourner au départ » (la case Départ de son joueur, sinon la plus proche ; sans perte de pièces).
  - Sans réponse, la clé est gardée et le pion attend. Un pion sans joueur attend.
- **Réglages** : chaque sortie (**Nord**, **Est**, **Sud**, **Ouest**, deux par ligne) **Libre** ou **Clé** (verrouillée ; toutes verrouillées par défaut), ce qui est proposé sans clé en plus d'attendre (**Non**, **↺** rejouer, **⌂** départ, **Tout** par défaut), et « Ouvert » : le nombre de manches de la partie pendant lesquelles le portail reste ouvert après une clé (0 : il se referme derrière le pion ; 10 : pour toujours, un raccourci débloqué pour tout le monde).
- Le module de dé **Passe-partout** n'ouvre pas les portails.
- **Aiguilleur** : niveau 15 à l'arrêt sur la case quand le portail est ouvert, 10 quand il est fermé.

### Case Trichaudron

- **Obtenir** : *Cartouche Trichaudron* = Cartouche Bonus / Malus + seau de lave (sans forme ; le seau vide est rendu). Sa case est couleur croûte de magma et montre un chaudron à trois cous.
- **Les coffres** : la cartouche se lie à des coffres **exactement comme la Cartouche Bonus / Malus** : clic sur un coffre (une main ou l'autre) pour l'ajouter ou le retirer, 8 au plus, dans l'ordre (leur numéro s'affiche dessus, cartouche en main) ; posée dans une case sans coffre, elle prend le coffre le plus proche ; le Pinceau lieur marche aussi. **Les lots sont ce que ces coffres contiennent vraiment** : rien n'est jamais créé, un lot gagné est **retiré du coffre**.
- **Les lots** : le menu de la cartouche choisit seulement **lesquels** : jusqu'à **5 objets** (une copie posée dans une case, la molette règle combien forment un lot ; plafonné par ce qu'il y a dans les coffres). Sans objet réglé : les **5 premiers objets différents trouvés** dans les coffres, autant qu'il y en a. Les lots en jeu **tournent au-dessus de la case** dans le [panneau de la case](#voir-les-infos-du-plateau) (visée, ou destination de son pion) : « Trichaudron », le nombre de lots en jeu.
- **Lots gagnés** (menu) : **Consommés** (par défaut) : un lot gagné n'est plus proposé sur cette case jusqu'à la fin de la partie, le Trichaudron a donc une tête de moins à chaque fois  ; **Permanents** : un lot gagné reste en jeu tant que le stockage en a.
- **Le choix** (deux boutons du menu) : **À l'aveugle** (par défaut) : les têtes ne montrent rien, les lots y sont mélangés à chaque apparition (la place d'une tête ne dit jamais son lot), on ne le découvre qu'au crachat ; **Vrai choix** : chaque tête montre son lot, qui flotte sous sa gueule.
- **Utiliser** (en partie seulement) : un pion qui **s'arrête** sur la case fait surgir le [Trichaudron](Trichaudron) du sol à côté (ou sur son [Bulle d'apparition](#bulle-dapparition)), dans un nuage de vapeur, avec **une tête par lot en jeu** (1 à 5 : une seule tête au centre, deux sur les côtés, les trois habituelles, quatre, ou cinq en éventail ; sa carapace a autant d'ouvertures que de cous). Ses têtes plongent dans sa cuve et ressortent chacune avec **un lot différent**, puis se tendent en se balançant mollement. Le joueur du pion **frappe ou clique sur une tête** pour la choisir (seul lui peut ; laissé seul 30 s, le Trichaudron en choisit une au hasard). La tête choisie se tourne vers le pion, **recule et se ramasse** un long moment, puis lui **crache au visage** : grande gerbe de vapeur et de lave, le lot qui vole avec. Qui se tient près du pion est éclaboussé aussi : **aucun dégât**, juste la vapeur dans la figure, un sursaut et la vue qui tressaute. Le lot est donné au joueur, **pris dans les coffres** (dans l'inventaire, le surplus tombe à ses pieds ; les pièces de la partie comptent comme des pièces, Pièces doublées compris : le supplément est pris aussi dans les coffres) ; le chat dit ce que cachaient les autres têtes (ces lots restent dans les coffres). Puis le Trichaudron s'enfonce dans un nuage de vapeur et le tour continue.
- **Sans coffre lié**, pendant une partie, les lots sont pris dans le **stockage du Contrôleur de Party** (son inventaire, puis ses coffres liés) ; le panneau affiche « Stockage du Contrôleur de Party ».
- **Rien à donner** : ni coffre ni partie (panneau « Ni coffre ni partie : il dort »), coffres (ou stockage) vides ou sans aucun des objets réglés, ou tous ses lots déjà gagnés pendant la partie (« Vide : il dort »), la case **dort** (son chaudron s'éteint, grisé) et l'arrêt n'a rien de spécial, jusqu'à ce qu'on remplisse les coffres.
- Le Trichaudron est un acteur de case : invulnérable, jamais sauvegardé, retiré à la fin avec les boîtes de ses têtes (même si la partie s'arrête au milieu). Pion sans joueur connecté : arrivée simple.
- **Aiguilleur** : niveau Bonus à l'arrêt.

### Case Arrivée

- **Obtenir** : *Cartouche Arrivée* = Cartouche + n'importe quelle bannière (sans forme). Sa case est framboise et porte un drapeau à damier.
- **Utiliser** (en partie) : un pion qui l'atteint **s'y arrête** (comme un Stop), le chat annonce « Steve arrive 1er ! » et la partie file vers sa fin selon le menu :
  - **Ensuite** : **Man.** (par défaut) : la manche en cours se termine pour tous, puis c'est la fin ; **Stop** : fin juste après ce tour ; **+1** : la manche se termine, puis un dernier tour pour ceux qui ne sont pas arrivés ; **Tous** : les pions arrivés **attendent** sur la case (leurs tours sont passés), la partie finit quand tous sont arrivés.
  - **Classement** : **Arrivée** (par défaut) : les arrivés d'abord, dans leur ordre d'arrivée, les autres ensuite aux étoiles ; **Étoiles** : comme une partie sans case Arrivée.
  - Seul le premier arrivé déclenche la fin ; les suivants s'ajoutent au classement.
- **Plusieurs pions** sur la même case Arrivée : ils rapetissent et tournent lentement autour de son centre, pour qu'on les voie tous.
- **Lier au Contrôleur de Party** ([Pinceau](#lier-les-cases)) : à la fin de la partie, les pions s'y rassemblent (voir [[Fin de la partie|Deroulement-d-une-partie#fin-de-la-partie]]).
- **Panneau de la case** : « Ensuite : … », « Classement : … ».

### Case Évènement

- **Obtenir** : *Cartouche Évènement* = Cartouche + horloge (sans forme). Sa case est violette et porte un point d'exclamation.
- **Utiliser** (en partie) : un pion qui s'y arrête lance un **temps mort** juste après son tour. Le reste, c'est ta redstone et tes commandes :
  - les [Antennes de Party](Deroulement-d-une-partie#antenne-de-party) réglées sur **Évènement** le captent, avec le **canal** de la cartouche (1 à 15) ; un [Aiguilleur](#aiguilleur-de-cases) sous la case donne aussi l'arrivée au comparateur ;
  - les joueurs de la partie **sortent par ses tuyaux** (liés au [Pinceau](#lier-les-cases), 8 au plus), un tuyau après l'autre ; sans tuyau, ils restent où ils sont ;
  - le temps mort finit quand son **sablier** est écoulé (barre en haut de l'écran : « Évènement · encore 0:42 »), quand une Antenne de Party réglée sur Évènement **en attente** reçoit un signal redstone, ou avec un [Magnéto de Party](Deroulement-d-une-partie#magnéto-de-party-party-rewinder) ;
  - puis chacun **revient là où il était** et la partie reprend, dans la même manche.
- **Menu** : **Sablier** (aucun, 0:30, **1:00** par défaut, 2:00, 5:00), **Canal des antennes**, couleur. Le sablier s'écrit partout de la même façon : boutons, panneau, barre, infobulles.
- **Panneau de la case** : « Sablier : 1:00 », « Tuyaux : 2 ».

### Case Mini-jeu

- **Obtenir** : *Cartouche Mini-jeu* = Cartouche + [carte de Party](Deroulement-d-une-partie#boucle-de-partie-pilotée-par-redstone) Mini-jeu (sans forme). Sa case est orange et porte « VS ».
- **Utiliser** (en partie) : un pion qui s'y arrête lance un **mini-jeu juste après son tour**, tiré du catalogue du Contrôleur de Party comme pour une carte Mini-jeu (même départ, même vote Prêt, mêmes gains), dans la même manche.
- **Formats** (menu, boutons à allumer, au moins un) :
  - **1 vs 1** : le joueur qui est tombé dessus contre **un seul** autre joueur ; les autres regardent (tuyaux spectateurs de la page s'il y en a). **Adversaire du 1 vs 1** : **Choisi** (il le choisit dans le chat en cliquant sur un nom, ou `/steveparty minigame_opponent <uuid>` ; sans réponse en 20 s, tiré au hasard) ou **Au hasard** ;
  - **1 vs tous** (par défaut) : ce joueur contre tous les autres ;
  - **Chacun** : chacun pour soi ;
  - **Équipes** : les équipes du plateau (2 vs 2, 1 vs 3… selon la couleur des cases), jamais chacun pour soi ;
  - **plusieurs allumés** : ce joueur choisit le format dans le chat parmi eux (ou `/steveparty minigame_mode <format>`) ; sans réponse en 20 s, tiré au hasard.
  - Si aucune page ne se joue dans le format, le chat le dit et le plateau décide, comme pour une carte.
- **Mini-jeu** (menu) : une [page de mini-jeu](Deroulement-d-une-partie#catalogue-et-pages-de-mini-jeux) posée dans la case du menu (prise sur le curseur, elle reste dans l'inventaire) : la case joue **toujours ce mini-jeu**, même hors du catalogue. Vide : tiré du catalogue. Clic droit : vider. Le Contrôleur de Party doit avoir un catalogue.
- **Panneau de la case** : « Format : 1 vs tous » ou « Format : au choix (1 vs 1, Chacun) », et « Mini-jeu : <titre> » avec une page.

### Case Étoile

- **Cartouche Étoile** (jaune) : la case est une case étoile. Au début d'une partie, l'**étoile de la partie** (l'objet Étoile de l'onglet Gains du [Contrôleur de Party](Deroulement-d-une-partie), une [Party Star](Etoiles#party-star) par défaut) se pose sur l'une des cases étoile actives du plateau, au hasard. Un grand faisceau de lumière doré monte de la case, visible de loin.
- **Menu** : **Prix** (pièces, 20 par défaut), **Vendue aux pions** « Au passage » (un pion qui passe s'arrête pour l'acheter, comme un arrêt boutique) ou « À l'arrêt », **Case désactivée** : l'étoile « repart » sur une autre case étoile ou « reste » en attendant.
- **L'hôte : un [Mula](Mula)**. Toute la partie, un Mula **attend avec l'étoile** sur la case qui l'a : sur la [Bulle d'apparition](#bulle-dapparition) de la case si sa cartouche y est liée, sinon en l'air à côté de la case, du côté opposé au chemin. Il **tient l'étoile** au-dessus de sa tête (une seule étoile : elle ne flotte plus au-dessus de la case, le faisceau reste) : quel que soit l'objet Étoile de la partie, c'est lui qu'il tient (un bloc de terre : un petit bloc de terre). En attendant, il joue avec, au hasard et jamais deux fois de suite le même jeu : la lance en l'air et la rattrape, la fait tourner sur une main, jongle d'une main à l'autre, la frotte pour la faire briller, la cache dans son dos puis la ressort ; sans Bulle, il se tourne vers le joueur le plus proche.
- **Un pion atteint l'étoile** : le Mula se tourne vers lui et la lui présente. **Pendant que le joueur choisit** (boutons « Acheter » / « Non merci » dans le chat, 15 s, puis achat automatique), il continue de jouer avec.
- **Achetée** : le prix part dans le stockage de la partie, une étoile du stockage va au joueur. Le Mula fait une petite danse (deux sauts, une pirouette), lance l'étoile qui file en arc vers le joueur (vers le pion s'il est loin) dans une traînée d'étincelles, applaudit puis salue de la main, et disparaît dans un scintillement. Si l'étoile part sur une autre case, il se tourne vers elle et la montre avant de partir : un nouveau Mula y apparaît déjà, l'étoile en main, dans un éclat d'étincelles.
- **Refusée**, ou **pas assez de pièces** : le Mula baisse la tête, la secoue lentement, soupire dans un petit nuage gris, puis se remet à attendre avec l'étoile.
- Le pion n'attend jamais le Mula : il repart dès que le choix est fait, ses adieux se jouent pendant ce temps. Le stockage vide : pas d'étoile à vendre, le Mula ne la présente pas.
- Le Mula est un acteur de case : hologramme invulnérable, jamais sauvegardé (refait aussitôt après un rechargement), retiré à la fin de la partie. Hors partie, ni Mula ni étoile.
- **Bulle d'une case Étoile** : son menu propose « **Avec l'étoile** » (par défaut : le Mula n'est là que tant que l'étoile est sur la case) ou « **Toujours visible** » : sur chaque case Étoile sans l'étoile, un Mula **dort** sur sa Bulle, les mains vides ; quand l'étoile arrive sur sa case, il se réveille avec, et celui qu'elle quitte se rendort.

### Piège

<img src="media/plateau-piege.png" width="480" alt="Trois cases piégées : des mâchoires à la couleur du poseur autour de chaque case, une icône au-dessus (pièce, flèche de recul, sablier)">

Le Piège est un power-up : il ne demande aucune cartouche, il se pose sur n'importe quelle case.

- **Obtenir** : en boutique (10 pièces par défaut), en récompense, comme les autres power-ups.
- **Vierge**, il vole **10 pièces**. **Accroupi + clic droit** ouvre son réglage, comme un livre et une plume : ce qu'il fait (**vol de N pièces**, 1 à 30 ; **recul de N cases**, 1 à 10 ; **perte du prochain tour** ; **vol d'un objet**), puis **Signer** : il fait cela pour de bon, ne se règle plus, et son infobulle montre « Signé par … : » suivi de son effet.
- **S'empile** avec les Pièges identiques (deux vierges, ou deux signés pareil : même effet, même nombre, même signataire). **Copie** à la table de craft, comme un livre écrit : un Piège signé + des Pièges vierges (sans forme) donnent autant de copies signées ; le signé reste dans la grille.
- **Poser** : pendant son tour, avant le lancer (un power-up par tour), clic droit : le piège se pose sur la case où **son propre pion** s'est arrêté. Tout le monde est prévenu, avec son effet. **Un seul piège par case** : sur une case piégée, il est refusé et gardé.
- **Visible de tous** : des mâchoires à la couleur du poseur entourent la case, à sa taille et dans son sens (petite, standard ou grande tuile, tournée de 45°, abaissée ou en pente ; petites mâchoires autour d'un point de passage), et une icône flotte au-dessus : une pièce barrée, une flèche de recul, un sablier, une main qui attrape. Le [panneau de la case](#voir-les-infos-du-plateau) dit son effet et qui l'a posé.

<img src="media/plateau-piege-45.png" width="360" alt="Les mâchoires d'un piège autour d'une tuile tournée de 45°">

- **Déclencher** : le prochain pion d'un **autre joueur** qui s'**arrête** sur la case le déclenche, au profit du poseur, puis le piège disparaît : les pièces (au plus ce que le joueur a) ou l'objet (jamais des pièces ni des étoiles) vont au poseur, sans passer par le stockage ni une cagnotte ; le recul suit le chemin d'où le pion vient, et la case d'arrivée joue son rôle ; un tour perdu est sauté au prochain tour du pion. Un Cadenas désarme le piège.
- Le poseur ne déclenche jamais son propre piège, ni ses autres pions (pas d'équipes sur le plateau : les pions d'un joueur sont son équipe). Passer sur la case ne fait rien. Un vol attend que le poseur et la victime soient connectés.
- Les pièges disparaissent à la fin de la partie (et au début de la suivante).

## REI (Roughly Enough Items)

Facultatif : le mod fonctionne sans. Si [REI](https://modrinth.com/mod/rei) est installé, Steve Party y ajoute toutes ses tuiles :

- la Tuile et la Tuile avancée dans leurs trois tailles (standard, petite, grande) ;
- une tuile par rôle (Simple, Stop, Départ, Inventaire, Boutique, Avancer +3, Reculer −3, Rejouer, Téléportation), qui montre sa face et sa cartouche.

La catégorie **Application de cartouche** explique comment donner un rôle à une tuile : tuile + cartouche → la tuile qui la contient (clic droit sur la tuile avec la cartouche, ou pose-la dans son emplacement). La Tuile avancée en contient jusqu'à 16 : la puissance de redstone choisit l'active. Sur une cartouche, **R** ou **U** montre les tuiles où elle va ; sur une tuile, **U** montre les cartouches qu'on peut y mettre.

## Choisir la cartouche active (redstone)

- **Redstone** : la puissance reçue (0 à 15) choisit l'emplacement actif : puissance 0 = emplacement 1, puissance 1 = emplacement 2… L'interface surligne l'emplacement actif.
- Le rôle, la couleur et les destinations suivent la cartouche active : une même case peut être bleue, puis rouge, puis une case Stop.
- **Astuces** : un comparateur ou un compteur redstone permet des cases qui changent à chaque tour.

## Aiguilleur de cases

- **Obtenir** :

  | | | |
  |---|---|---|
  | torche de redstone | levier | |
  | lingot d'or | tuile | lingot d'or |
  | lingot de fer | redstone | lingot de fer |
- **Aspect** : une petite case sur la plaque redstone, avec un levier d'aiguillage. Le levier montre la puissance reçue : penché d'un côté à 0, de l'autre à 15. La torche s'allume dès qu'il est alimenté.
- **Utiliser** : le lier à ses cases au **Pinceau lieur**, de l'aiguilleur vers chaque case (repeindre : délie). Pas de cartouche, pas d'écran : clic droit (main vide ou Clé à molette) le rappelle. Un aiguilleur posé avant, avec une cartouche, garde ses cases et rend la cartouche (posée sur lui).
- **Redstone (entrée)** : la puissance reçue par l'aiguilleur remplace celle des cases listées : elle choisit leur cartouche active. Retirer l'aiguilleur : les cases reprennent leur propre redstone.
- **Redstone (sortie)** : un comparateur sur l'aiguilleur **capte les évènements** de ses cases, en partie ou hors partie. Un pion qui s'arrête sur une case liée : impulsion de **10 ticks** au niveau de son rôle ; un pion qui passe dessus : niveau **1** pendant **4 ticks**.

  | Niveau | Évènement |
  |---|---|
  | 15 | case simple (ou sans cartouche) |
  | 14 | Bonus |
  | 13 | Malus |
  | 12 | case objet vide |
  | 11 | départ |
  | 10 | case Stop (arrivée forcée) |
  | 9 | Rejouer |
  | 8 | Téléportation |
  | 7 | Avancer |
  | 6 | Reculer |
  | 5 | arrêt Boutique (tuile boutique, ou pion retenu par un checkpoint boutique) |
  | 1 | un pion passe |
  | 0 | rien |

  Tous les niveaux sont pris : les nouvelles cases réutilisent ceux qui leur ressemblent. Barrage : **15** quand un pion le franchit, rien quand il est arrêté. Portail à clé : **15** portail ouvert, **10** portail fermé. Cagnotte : **14** (Bonus).

  L'info-bulle de l'aiguilleur rappelle ce tableau. La sortie du comparateur n'alimente pas l'aiguilleur : menez-la ailleurs.
- **Astuces** : un seul levier change tout un plateau à distance ; un comparateur + des lampes ou un piston réagissent à ce qui se passe sur le plateau.

## Bulle d'apparition

La **Bulle d'apparition** (Spawn Bubble) dit où apparaît la créature d'une case à créature ([Frousseux](Frousseux), [Glandouille](Glandouille), [Mistigri](Mistigri), [Trichaudron](Trichaudron), le [Marchand en carton](#cartouche-boutique) d'une case Boutique, le [Pétaroule](Petaroule) d'une case [Avancer / Reculer](#case-avancer--reculer), le [Mula](Mula) d'une [case Étoile](#case-étoile)) et dans quel sens elle regarde.

- **Obtenir** : un bloc de verre posé sur un [Bulleur](Bulleur) donne 1 Bulle.
- **Poser** : une fine plaque bleue, et au-dessus une **bulle de savon** cubique qui sort de la plaque en gonflant. La bulle flotte doucement de haut en bas ; sa pellicule est presque transparente, ses bords irisés (cyan, lavande, rose, une pointe de vert-jaune) changent lentement de teinte, un reflet passe sur ses faces. On la traverse, plaque comprise ; on la vise pour la casser à la main, et sa bulle éclate. **Pendant une partie**, plaque et bulle sont invisibles ; Pinceau, Clé à molette, cartouche en main ou Casque d'explorateur allumé : elles réapparaissent.
- **Le sens** : la créature regardera vers celui qui l'a posée, dans 16 directions comme un panneau, diagonales comprises. La plaque marque la plus proche des 8 directions principales (le repère jaune) ; dans la bulle, une **flèche bleue** montre la direction exacte.
- **Dans la bulle** : la flèche tant qu'aucune case n'y est liée ; liée, une **miniature de la créature** de la case, tournée dans son sens (le Marchand en carton sorti de sa boîte), qui flotte avec la bulle ; plusieurs cases liées : leurs créatures à tour de rôle, 2 secondes chacune. Au-delà de 8 blocs, la flèche. Une créature « toujours visible » pendant une partie : la bulle est vide, la vraie créature est là ; hors partie, la bulle est vide et la créature se montre **en transparence** là où elle se tiendra, à sa vraie taille ; elle s'efface en s'éloignant et laisse place à la flèche au-delà de 8 blocs.
- **Lier** : au [Pinceau lieur](#lier-les-cases), de la case vers la Bulle. Une seule par case.
- **Clé à molette** (son outil) : clic droit ouvre son **menu** :
  - **Sa créature apparaît** : « À l'arrivée » (par défaut : seulement quand un pion s'arrête sur la case) ou « **Toujours visible** » : pendant une partie, la créature **habite le plateau** ; elle apparaît sur sa Bulle au début de la partie, attend là sans bouger (animations de repos, elle ignore les joueurs), joue sa séquence quand un pion tombe sur sa case, revient sur sa Bulle ensuite et disparaît à la fin de la partie.
  - **Hauteur** : 0, la créature est au sol ; de −4 à +8 blocs, par demi-bloc (Maj : par bloc, la molette aussi). La bulle monte (ou descend) d'autant et la créature apparaît sous elle, même au-dessus du vide ou sous le sol. Entre la bulle et la plaque montent de **petites bulles** : chacune sa taille, sa vitesse et son balancement, elles accélèrent en montant et éclatent en haut.
  - **Orientation** : < / > tournent la Bulle d'un seizième de tour (22,5°) ; entre les deux, un cadran montre où regardera la créature (nord en haut, son nom au survol).
- Accroupi + clic droit avec la Clé à molette : [copie ses réglages](#copier-les-réglages), puis les colle sur d'autres Bulles.
- **Pinceau, Clé à molette ou cartouche en main**, ou Casque d'explorateur allumé : une étiquette au-dessus de la bulle, « Bulle d'apparition » (« · toujours visible » quand sa créature habite le plateau).
- **Sans Bulle** : la créature apparaît à côté de la case, du côté du pion. Une Bulle cassée est oubliée par toutes les cases qui y étaient liées.
- Comme toutes les créatures invoquées par une case, c'est un **hologramme** : invulnérable, aucun butin ni expérience, on ne peut ni l'apprivoiser, ni le monter, ni le pousser ; il n'est jamais sauvegardé (recréé au rechargement en pleine partie). On ne peut pas le **viser** : le viseur passe à travers jusqu'au bloc derrière (la plaque, une case), sauf quand son spectacle attend des coups (la défense du Frousseux, les têtes du Trichaudron).
- Le panneau de la case (outil en main) dit « Créature : à côté de la case », « dans la bulle x y z » ou « vit dans la bulle x y z ».

## Pinceau lieur

<img src="media/plateau-icone-pinceau.png" width="64" alt="Pinceau lieur">

- **Obtenir** (recette débloquée avec de la redstone) :

  | | | |
  |---|---|---|
  | | | plume |
  | | redstone | |
  | bâton | | |

### Lier les cases

- **Maintenir le clic droit en balayant** les tuiles, dans l'ordre où les pions les parcourront : chacune est liée à la suivante. Vise jusqu'à **32 blocs**, les tuiles telles que tu les vois (un balayage rapide n'en saute aucune). Relâcher termine le trait.
- Le trait se peint comme de la peinture fraîche, qui sèche puis disparaît en 3 s. Un frottement doux de pinceau accompagne le geste.
- **Repasser sur un lien dans le même sens** : il est effacé. Dans l'autre sens : le retour est ajouté, les deux sens sont gardés.
- **Départs** : du Contrôleur de Party vers chaque case de départ (ou l'inverse), le départ est lié ; repeint, il est délié. Seuls ces départs comptent pour la partie. **Vers** une case de départ, rien n'est lié (« Rien ne mène à une case départ », en rouge dans la barre d'action) : le trait repart d'elle.
- **Tuyaux d'un évènement** : d'une [case Évènement](#case-évènement) vers l'embouchure d'un tuyau (le côté visé) : les joueurs en sortent pour l'évènement ; repeint, délié. Pointillés violets.
- **Arrivées et podiums** : du Contrôleur de Party vers une case Arrivée (ou l'inverse), vers un podium (n'importe quel bloc de la colonne : tout son groupe compte) ; repeint, délié. Les tuiles traversées en chemin ne sont pas liées. À la fin de la partie, les meilleurs pions montent sur les podiums, les autres se rassemblent sur les cases Arrivée (voir [[Fin de la partie|Deroulement-d-une-partie#fin-de-la-partie]]).
- **Suggestions** : pinceau en main, sans tracer, viser une case qui ne mène nulle part montre en **flèches grises** la case la plus proche vers laquelle rien ne mène (jamais un départ). Viser le Contrôleur de Party les montre vers ses départs pas encore liés, et vers le coffre le plus proche pour son stockage (sans coffre, un **coffre fantôme**, transparent, à 1-2 blocs, son loquet tourné vers le contrôleur). Une case à créature sans Bulle d'apparition montre une **bulle fantôme** là où sa créature apparaît : la vraie Bulle d'apparition, transparente, tournée vers toi comme si tu la posais. Les fantômes restent visibles derrière l'eau et le verre. Rien n'est lié tant qu'on ne peint pas.
- **Tutoriel** : tant qu'il n'est pas fini, pinceau en main, des notifications comme celles de Minecraft (en haut à droite, avec leur son et une barre de progression) guident : lier le Contrôleur de Party à un départ, les départs au plateau, 4 liens entre cases, puis retirer un lien. Sans Contrôleur de Party ou départ à proximité, l'étape suivante passe d'abord. Retenu par joueur sur cet ordinateur ; `/brushtutorial reset` le relance.
- **Liens qui pendent** (vers une case sans tuile) : ils apparaissent en fantômes ; les peindre depuis leur tuile les efface.
- **Un pâté** : s'attarder sur un endroit sans tuile y lie la dernière tuile du trait ; la case est prévue pour une tuile et reste un fantôme jusqu'à ce qu'on en pose une.
- **La cible décide** : de la tuile vers une **autre case**, c'est une destination ; vers un **coffre** (tout bloc à inventaire : coffre, coffre piégé, tonneau, shulker…), un coffre de sa cartouche si elle en prend ([Inventaire](#cartouche-bonus--malus), [Trichaudron](#case-trichaudron), [Boutique](#cartouche-boutique)), ajouté à la fin de sa liste ; vers un [Bulle d'apparition](#bulle-dapparition), l'endroit où apparaît la créature de sa case ([Frousseux](Frousseux), [Glandouille](Glandouille), [Mistigri](Mistigri), [Trichaudron](Trichaudron), Boutique, Avancer / Reculer), un seul (un nouveau remplace l'ancien). Ce que sa cartouche ne prend pas est refusé, en rouge dans le chat (« sa cartouche ne prend pas de coffre », « sa cartouche n'invoque pas de créature ») ; sur tout autre bloc, rien n'est fait.
- **Voir les liens** : pinceau en main, chaque case montre ses liens en chevrons : verts vers ses destinations, bleus vers ses coffres ; vers sa Bulle d'apparition, des **pointillés irisés**, bleu turquoise côté case, rose côté bulle, qui glissent doucement vers elle ; sur la case visée, ses coffres portent leur numéro dans l'ordre. Une case qui prend des coffres sans en avoir montre des **pointillés bleus** vers le Contrôleur de Party le plus proche, étiqueté « Stockage du Contrôleur de Party » quand on le vise. Le [Casque d'explorateur](#voir-les-infos-du-plateau) encadre les coffres et le Repère de la case visée.
- **Coffres alentour** : pinceau (ou cartouche qui prend des coffres) en main, un petit coffre flotte au-dessus de chaque coffre qu'on peut lier : gris quand rien ne le lie, sur une plaque verte avec son numéro quand une cartouche ou le stockage du Contrôleur de Party le lie.
- **[Relie] et [Se relie]** : dans l'infobulle, **[Relie]** (une chaîne) marque ce qui crée des liens d'un clic : le pinceau, les cartouches, la Page de mini-jeu, la Clé du Marchand, la Télécommande. **[Se relie]** (une cible) marque les blocs auxquels on les lie : coffres et tout bloc à inventaire (vanilla compris), tuiles, Bulle d'apparition, tuyaux, podiums, Socle de mât d'arrivée, Magnéto de Party, Étal du marchand, Caisse enregistreuse, Contrôleur de mini-jeu, Contrôleur de Party et les blocs du plateau qui tiennent une cartouche (un Magnéto de Party y est lié au pinceau).
- **Blocs disparus** : un objet [Relie] en main (cartouche, Clé du Marchand, Télécommande de mini-jeu), viser l'emplacement d'un bloc lié qui n'est plus là et faire clic droit oublie ce lien, comme le pinceau efface ses fantômes. La Page de mini-jeu oublie seule ses liens vers des blocs disparus.
- **Ancre** : la dernière tuile peinte. Clic droit sur un **coffre** : l'ajoute aux coffres de cette case (Inventaire, Trichaudron, Boutique) ou l'en retire.
- **En main secondaire** : chaque tuile posée est liée à l'ancre et orientée, jusqu'à **10 blocs** ; plus loin, elle n'est pas liée (il faut la peindre).
- Les tuiles gardent l'orientation de leur pose : un lien ne les tourne pas.
- **Erreurs** (pas de cartouche à mettre, tuile trop loin…) : en **rouge dans le chat**, la même pas plus d'une fois toutes les 3 s.

### HUD et roue

Pinceau en main, son **HUD** se place juste au-dessus de la barre d'objets, à la place du nom de l'objet (caché pendant ce temps) ; le Marteau à pochoirs utilise la même disposition. Il ne montre que ce que fera le prochain trait :

- **Mode remplacement** (une sorte de cartouche choisie dans « Mode de liaison ») : une pastille **orange** « [cartouche de la tuile visée, ou une Tuile] → [nouvelle cartouche] » (avec le nombre qu'il en reste, en survie), rien d'autre. Visée sur une tuile dont la cartouche a un **rôle** (Trichaudron, Boutique, Mistigri… : tout sauf la Cartouche simple), la pastille passe au **rouge** : ce rôle serait perdu. Seule la case **d'où part** un nouveau chemin est remplacée (vide, elle la reçoit), et seulement **une fois le lien fait** : la case qu'il atteint garde la sienne (vide, elle le reste) ; toucher une case sans rien lier, effacer un lien, lier sa **Bulle d'apparition** ou un **coffre** ne remplace rien. Une cartouche remplacée revient dans l'inventaire (au sol s'il est plein) ; annuler défait le lien et le remplacement ensemble, la cartouche reprise et rendue de nouveau.
- **Garder leur cartouche** : rien, sauf visée sur une tuile vide : la **cartouche** qu'elle recevra et combien il en reste.
- Plus aucune cartouche à mettre (survie) : case rouge grisée et « Aucune Cartouche de réserve pour cette tuile ».
- Une plaque verte avec le **niveau** seulement quand un niveau de **Liaison par courant** est choisi.
- Le rappel des commandes, en transparence, seulement les 5 premières secondes après avoir pris le pinceau en main.

<img src="media/plateau-pinceau-roue.jpg" width="480" alt="Roue du pinceau, secteur « Mode de liaison » survolé avec son explication">

**Clic gauche** : la roue du pinceau. Maintenir et relâcher sur un secteur, ou cliquer puis cliquer sur un secteur. **Survoler un secteur** affiche ce qu'il fait.

| Secteur | Effet |
|---|---|
| Liaison par défaut | lie la cartouche active de chaque tuile |
| Liaison par courant | ouvre les niveaux 0 à 15 : lie la cartouche d'un emplacement précis des **Tuiles avancées** et checkpoints (une tuile simple ignore le niveau) |
| Mode de liaison | « Garder leur cartouche » : les tuiles gardent la leur, une tuile vide reçoit une Cartouche de l'inventaire. Ou une **sorte de cartouche** (avec son nombre) : la tuile d'où part un nouveau lien reçoit celle-ci à la place de la sienne, rendue, liens gardés ; la tuile atteinte garde la sienne |
| Annuler / Rétablir | le dernier lien ; l'ancre suit. Aussi `/steveparty board undo` et `redo` |

### Vue du plateau et diagnostic

<img src="media/plateau-vue-du-plateau.jpg" width="560" alt="Vue du plateau : chemins de chevrons, numéros de pas, Départ, « ? » à la bifurcation, « ! » à l'impasse, HUD">

- **Pinceau en main** (l'une ou l'autre main), ou **Casque d'explorateur** porté lampe allumée, à moins de **48 blocs** : chaque lien est un chemin de chevrons qui défilent vers la case suivante, une couleur par branche. Chaque case porte une plaque : son nombre de pas depuis le départ le plus proche, « Départ » en vert, « ? » doré aux bifurcations, « ! » rouge aux impasses, « ! » orange aux cases injoignables. Les cases Téléportation d'un même réseau sont liées par des arcs pointillés de la couleur du réseau (une case à liens TP : un arc vers chacun) ; une case seule de son réseau porte un « ! » violet. Le lien d'une case vers elle-même est gardé mais pas dessiné : il ne fait pas de bifurcation, l'autre chemin garde sa couleur. Vous seul la voyez.
- **Diagnostic** : onglet État du [[Contrôleur de Party|Deroulement-d-une-partie]], ou `/steveparty board check [pos]`. Liste les problèmes, positions cliquables (téléportation pour les opérateurs) : pas de départ, impasses, cases injoignables, liens vers un bloc qui n'est pas une case, cases sans coffre (pour information : elles puisent dans le stockage du Contrôleur de Party), cases boutique sans offre, cases Téléportation seules de leur réseau, Aiguilleurs mal réglés, départs sans pion. Le lancement d'une partie en affiche un résumé (sans la bloquer).

<img src="media/plateau-diagnostic.jpg" width="660" alt="Diagnostic du plateau dans le chat">

## Voir les infos du plateau

Trois couches, chacune à sa place ; une couche ne répète pas celle du dessous, elle s'empile au-dessus.

<img src="media/plateau-infos-case.png" width="420" alt="Case visée (un pion dessus) : son panneau au-dessus du nom du pion, ses objets qui tournent autour"> <img src="media/plateau-infos-destination.png" width="420" alt="À un embranchement : le bout de chaque chemin sur une plaque dorée">

| Couche | Quand | Ce qui s'affiche |
|---|---|---|
| **Jeu** (tout le monde, rien en main) | vous **visez une case** (jusqu'à 16 blocs ; viser un pion, c'est viser sa case) ; la case où **votre pion va s'arrêter** pendant son déplacement, et à un embranchement le bout de chaque chemin (plaque dorée) | le **panneau de la case** : son rôle en titre, puis ce qui vous arrive là, une ligne par effet (« +3 » objet gagné, « −4 » objet pris, « Cagnotte 14 », « −1 au passage », « ≥ 7 pour passer », portail Ouvert / Fermé, le piège et qui l'a posé…), avec la pièce et l'étoile de la partie. Une règle n'apparaît que si elle change quelque chose. Plus de 4 objets : ils tournent en anneau autour de la case. Visée de 16 à 32 blocs (ou panneau hors de la vue) : une petite carte à gauche de l'écran, à mi-hauteur, avec le titre et les lignes, sans coordonnées |
| **Construction** (pinceau, Clé à molette, cartouche en main) | tant que l'outil est en main | en plus, sous un second trait, les réglages de la case (plafond de la cagnotte, sorties bloquées du portail, réseau de téléportation…) ; l'outil garde ses vues : vue du plateau (pinceau), destinations encadrées, coffres numérotés (Cartouche Bonus / Malus) |
| **Explorateur** (casque d'explorateur porté, lampe allumée, touche G) | toujours | la vue du plateau, les détails de construction des cases proches, les chiffres exacts de la case visée (stock des coffres, sentences rares de Mistigri) **et le panneau réduit de toutes les cases à moins de 8 blocs** (titre et valeur clé) |

<img src="media/plateau-infos-pinceau.png" width="280" alt="Clé à molette en main : le panneau du portail et ses réglages sous un second trait"> <img src="media/plateau-infos-casque.png" width="280" alt="Casque porté : détails de construction, panneau de la case visée et des cases proches"> <img src="media/plateau-infos-loin.png" width="280" alt="Case visée de loin : sa petite carte à gauche de l'écran">

Sans casque, on ne voit jamais toutes les cases à la fois. Les mâchoires et l'icône d'un piège, les portails, l'étoile disent *qu'il y a* quelque chose ; le panneau dit *quoi*.

## Clé à molette

- **Obtenir** :

  | | |
  |---|---|
  | redstone | lingot de fer |
  | redstone | redstone |
  | redstone | |
- **Clic droit sur une case** : ouvre ses cartouches, sans s'accroupir.
- **Une autre cartouche en main secondaire**, clic droit sur une case : échange sa cartouche, liens gardés.
- Clic sur le Contrôleur de Party : ouvre son écran. Règle aussi podiums et [[mâts d'arrivée|Mat-d-arrivee]].
- Main vide sur un bloc qui ne s'édite qu'à la Clé à molette (case, Bulle d'apparition, socle de mât) : « S'édite avec la Clé à molette » dans la barre d'action.
- Casse en un coup tout bloc en [[plastique|Plastique]].
- Les liens ne se font pas à la Clé à molette : ils se peignent au [Pinceau lieur](#pinceau-lieur).

### Copier les réglages

Accroupi, la Clé à molette copie les réglages d'un bloc et les colle sur les blocs du même type. Le clic droit simple garde son effet (écran, mode…).

| Geste (accroupi + clic droit) | Effet |
|---|---|
| sur un bloc, Clé vide (ou réglages d'un autre type) | **copie** ses réglages : « Réglages copiés : … » ; la Clé brille, son infobulle dit « Réglages : … » |
| sur un bloc du type copié | **colle** : « Réglages collés sur … » |
| dans le vide | vide la Clé |

| Bloc | Ce qui est copié |
|---|---|
| case, Checkpoint, Interrupteur à saut, Tirelire, Looting Box | les réglages de leurs cartouches (menu de la cartouche), collés sur une cartouche **du même type** déjà là ; sur le même bloc, aussi le mode et la durée de l'Interrupteur, la cible de la Tirelire |
| podium | son mode (un mode d'impulsion ne va que sur un podium redstone) |
| socle de mât | ce qu'il compte, quels joueurs, le rayon |
| Contrôleur de Party | ses règles (pages Réglages et Gains, manches), pas les coffres de sa banque |
| Bulle d'apparition | quand sa créature apparaît, la hauteur, l'orientation |
| Magnéto de Party | son mode |
| Antenne de Party | son moment, jamais l'attente |
| panneau routier | sa plaque |
| Contrôleur de mini-jeu | sa page, en créatif seulement |

- **Jamais d'objets en survie** : seuls les réglages passent. Une case vide reste vide (« Mets d'abord une Cartouche … ») ; les objets de la cible ne sont jamais retirés. En **créatif**, une copie des cartouches (ou de la page) remplit ce qui est vide.
- **Jamais les liens** ni les positions (destinations, coffres, Bulle liée) : ils se peignent au Pinceau lieur. La Pipette des écrans de case fait l'inverse : elle copie les destinations d'une cartouche, pas ses réglages.
- Coller demande le droit de modifier le bloc, comme son écran (pas en aventure ; en partie, le Contrôleur de Party seulement par un opérateur).

### Commandes de plateau (opérateurs)

<img src="media/plateau-modele-boucle.jpg" width="400" alt="Boucle posée par /steveparty board template loop">

| Commande | Effet |
|---|---|
| `/steveparty board copy <de> <à>` | copie un morceau de plateau (liens compris), par rapport à votre position |
| `/steveparty board paste [0\|90\|180\|270] [keep_outside_links]` | le colle, tourné ; les liens internes suivent, ceux qui sortent sont coupés (ou gardés) ; annulable |
| `/steveparty board template loop\|line <nombre> [espacement]` | pose devant vous des tuiles liées et orientées, la première est un départ |
| `/steveparty board translate <de> <à> <dx> <dy> <dz>` | après avoir déplacé des cases avec un autre outil (WorldEdit), déplace leurs liens et coffres |

- Une case prise par Ctrl + clic molette arrive **sans ses liens**.

## Déplacement sur le plateau

<img src="media/plateau-bifurcation.jpg" width="320"> <img src="media/pions-sur-les-cases.jpg" width="320">

- Chaque Tuile ou Tuile avancée atteinte = 1 pas ; un Checkpoint = 0 pas. Au passage d'un pion, la tuile lâche quelques scintillements de sa couleur.
- Bifurcation : des flèches apparaissent pour le propriétaire du pion (sinon le joueur le plus proche) ; clic droit **main vide** sur une flèche pour choisir.
- Destination à plus de 50 blocs : le pion s'y téléporte.
- Fin des pas sur une case : son rôle s'active (son + effet de la cartouche). Détails : [[Pions|Pions]].

### Retour des cases

<img src="media/plateau-arrivee-bonus.jpg" width="440" alt="Arrivée sur une case Bonus : étoiles dorées, anneau bleu, message">

- **Passage** (pendant une partie) : un petit « plop » discret et quelques scintillements.
- **Arrivée** sur la case finale (ou arrêt par une case Stop) : court jingle, gerbe de particules et anneau aux couleurs de la case, selon son rôle, et un message dans la barre d'action des joueurs de la partie.

  | Rôle | Effet | Message |
  |---|---|---|
  | Bonus (objet donné) | arpège montant, étoiles dorées | « ✦ … tombe sur une case Bonus ! » |
  | Malus (objet pris) | « womp » descendant, bouffées rouges | « ✖ … tombe sur une case Malus… » |
  | objet (rien à donner ni prendre) | petit pas de bois, scintillements orange | « … tombe sur une case objet » |
  | départ | petite fanfare, étincelles | « ★ … revient sur la case départ ! » |
  | Stop | arrêt net en deux tons | « ✋ Stop ! … doit s'arrêter ici » |
  | autre | confirmation en deux notes | « … s'arrête sur une case » |
- **Hors partie** : un pion qui arrive sur une nouvelle case fait juste un « plop » discret. Un joueur qui marche sur une case ne fait aucun son.
