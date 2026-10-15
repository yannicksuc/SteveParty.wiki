# Déroulement d'une partie

Un Contrôleur de Party lance la partie, enchaîne les manches et les mini-jeux ; un Magnéto de Party la fait avancer, rejouer ou reculer à la redstone.

<img src="media/partie-poste-de-commande.jpg" width="660">

**En bref** : [[pions|Pions]] liés aux [[cases de départ|Plateau-et-cases]] → « Lancer la partie » (ou levier) sur le Contrôleur de Party → chacun lance un dé pour l'ordre → les manches réglées (un tour par pion + un mini-jeu) → fin.

## Contrôleur de Party

<img src="media/partie-controleur-de-fete.jpg" width="320">

- **Obtenir** :

  | | | |
  |---|---|---|
  | carte | verre | torche de redstone |
  | lingot d'or | coffre | lingot d'or |
  | lingot de fer | redstone | lingot de fer |
- **Utiliser** :
  - **Clic droit** : ouvre son tableau de bord à cinq onglets, qui tient en entier même avec une grande échelle d'interface. Chaque page a un « i » jaune en haut à droite : le survoler explique à quoi elle sert ; survoler un emplacement ou un bouton dit ce qu'il fait. Un « ! » sur un onglet signale ce qui manque (plateau, pions, catalogue) ; survoler l'onglet dit quoi.
    - **État** : liste ce qu'il faut pour lancer une partie (cliquer sur une ligne mène à l'onglet qui la règle ; « Lancer la partie » ne s'active que lorsque tout est prêt), puis la suit : la manche, l'étape, ce qui se passe et le joueur en tête, avec une **frise des étapes** : l'étape en cours en doré, les suivantes dans l'ordre (la tête du joueur dont ce sera le tour, les mini-jeux, les évènements), avec le numéro de chaque tour ; la molette la fait défiler. À la fin, le podium et « Nouvelle partie ».
    - **Joueurs** : les pions dans l'ordre de jeu, leur joueur, leurs étoiles, leurs pièces et le classement.
    - **Programme** : l'emplacement du Catalogue de mini-jeux (ses mini-jeux sont listés dans son infobulle) et les **24 emplacements** de [cartes de Party](#boucle-de-partie-pilotée-par-redstone). Sans carte, la partie par défaut s'affiche en cartes translucides (Tour de jeu, Mini-jeu, Répéter autant de fois que de manches) ; poser une carte écrit votre propre programme. Avant de lancer, l'onglet montre la même frise pour le programme posé, boucles Répéter et Début de séquence déroulées.
    - **Gains** : ce que la partie paie après chaque mini-jeu, selon la place : Pièces et Étoiles pour la 1re à la 4e place et pour les participants, de **0 à 99** chacun (défaut : 10 / 5 / 3 / 1 Pièces, 0 pour les participants, 0 Étoile). À partir de la 5e place, on est participant. En équipe, chaque membre reçoit le gain de la place de son équipe ; les ex æquo reçoivent le même gain. Au-dessus de chaque colonne, l'objet qui sert de **Pièce** (l'objet [Pièce](Objets-divers#pièce) par défaut) ou d'**Étoile** (la [Party Star](Etoiles#party-star) par défaut) : clic avec un objet pour le changer (rien n'est pris), à main vide pour revenir à celui par défaut. Pendant la partie, les messages, l'infobulle des cases, l'interface, les infobulles et les menus des cartouches (« Prix (Pépite d'or) ») nomment ces objets par leur nom (dans la langue de chaque joueur, ou leur nom personnalisé s'ils sont renommés) et écrivent les quantités « 5 × Pépite d'or ».
      - **Stockage** : le Contrôleur de Party a **son propre inventaire** de 27 cases, comme un coffre : le bouton **Stockage** de l'onglet Gains l'ouvre (pour qui peut modifier le contrôleur). Les entonnoirs le remplissent et le vident ; cassé, le contrôleur lâche son contenu. Le Contrôleur de Party ne crée aucune Pièce ni Étoile : tout ce que la partie paie vient de son stockage, et tout ce qu'elle prend y retourne.
      - **Coffres liés** (en option, pour la capacité ou l'automatisation) : une [Cartouche Bonus / Malus](Plateau-et-cases#cartouche-bonus--malus) dans la case à côté du bouton Stockage y ajoute ses coffres (clic droit sur un coffre, une main ou l'autre, ou le Pinceau lieur ; de nouveau pour l'oublier).
      - **Ordre** : la partie prend d'abord dans l'inventaire du contrôleur, puis dans les coffres liés dans leur ordre ; ce qu'elle reçoit (prix d'une étoile, objets pris aux joueurs) va au premier endroit qui a de la place, dans le même ordre. Tout passe par là : gains des mini-jeux, achat d'étoile, cases sans coffre ([Inventaire](Plateau-et-cases#cartouche-bonus--malus), [Trichaudron](Plateau-et-cases#case-trichaudron)).
      - Après chaque mini-jeu, le contrôleur y prend les Pièces et Étoiles de la partie (exactement les mêmes objets), en payant la 1re place d'abord, puis les suivantes, les participants en dernier. Si le stockage ne suffit pas, un joueur reçoit ce qui reste et les suivants rien, et le chat le signale. Un coffre lié absent ou dans un chunk non chargé est sauté.
      - L'onglet Gains et la ligne « Stockage » de l'onglet État indiquent ce que contient le stockage et s'il suffit pour un mini-jeu complet. La partie peut toujours être lancée stockage vide.
      - **Rien ne naît de rien** : toute Pièce (ou Étoile) reçue pendant une partie sort du stockage, d'un autre joueur ou d'une cagnotte ; toute Pièce prise va quelque part. Le stockage paie les gains des mini-jeux, les étoiles achetées, les [faces Pièces](Des#faces-spéciales) (et le supplément de *Pièces doublées*), la base des [Cagnottes](Plateau-et-cases#cagnotte), le stock des Boutiques, des Trichaudrons et des cases Inventaire sans coffre. Il reçoit le prix des étoiles, les paiements des Boutiques, les [faces Dette](Des#faces-spéciales) et les amendes du [Mistigri](Mistigri). Un stockage vide ne donne rien (« le stockage est vide »). Hors partie, il n'y a pas de stockage : ces effets ne donnent ni ne prennent rien.
      - **Objets utilisés** : ce que la partie consomme y retourne : un power-up utilisé, un [dé à module Power-up](Des#modules-de-dé) lancé, une [Clé de portail](Plateau-et-cases#portail-à-clé) utilisée. Stockage plein : l'objet tombe sur le Contrôleur de Party et son joueur le lit en rouge dans le chat. Stockage infini : il l'absorbe, sans message.
      - **Stockage infini** : le bouton **∞** à côté du bouton Stockage (onglet Gains) le rend inépuisable : tout ce que la partie lui demande est fourni à volonté, et ce qu'on y dépose disparaît ; son inventaire et ses coffres liés ne servent plus. Seul un joueur en **créatif** ou **opérateur** peut l'activer ou le désactiver (le bouton est grisé pour les autres, et le serveur vérifie). Un Contrôleur de Party **posé en créatif** démarre en stockage infini (posé en survie : non), toujours modifiable. Un **∞ doré** flotte alors au-dessus du Contrôleur de Party ; le même ∞ précède la ligne « Stockage : infini » du tableau de bord et la ligne « Stockage infini » du panneau des cases qui s'en servent. Les coffres liés à la cartouche d'une case gardent la priorité. Toutes les cases de son plateau sans coffre lié (objet, boutique et son marchand, Trichaudron…) s'en servent pendant la partie ; leur panneau et le stock de la boutique l'indiquent dès la construction. L'onglet Gains, la ligne « Stockage » de l'onglet État et le panneau des cases indiquent « Stockage infini ».
    - **Réglages** : le nombre de manches (**1 à 50**), puis deux interrupteurs sur une ligne : la « Manche de chauffe » et la « **Partie rapide** ». Partie rapide : les [dés](Des) s'arrêtent seuls 5 s après être au-dessus du pion, et les mini-jeux démarrent sans temps de lecture (description d'un bloc dans le chat), avec un décompte de **3 s**.
    - Les étoiles et pièces d'un joueur sont ces objets dans son inventaire ; classement aux étoiles puis aux pièces, les égalités partagent le rang pendant la partie ; à la fin, le meilleur dé de départ départage (un seul gagnant). Les [[boutiques|Boutiques]] peuvent vendre contre la Pièce.
    - Seul un joueur qui peut construire à cet endroit modifie les réglages ; pendant une partie, seuls un opérateur ou un [Maître du jeu](Pions). Arrêter la partie : ceux-là et celui qui l'a lancée depuis le tableau de bord (lancée à la redstone : n'importe quel joueur de la partie) ; pour les autres, le bouton est grisé et son infobulle dit qui peut. Tout le monde peut « Suivre » la partie pour afficher son [interface](#interface-de-partie).
  - Clic droit avec un Catalogue de mini-jeux : l'insère (l'ancien vous revient).
  - Accroupi + clic droit main vide : reprend le catalogue (refusé tant que le contrôleur est alimenté).
- **Redstone** : un front montant **démarre** la partie aussi (si aucune n'est en cours). Un comparateur lit la **phase** : 0 repos, 1 préparation, 2 tour, 3 mini-jeu, 4 attente d'une antenne, 5 fin.
- **Astuces** : touche **M** (« Configurer l'interface de Party ») pour disposer l'interface. Le contrôleur ne prend que les cases de départ liées à lui au [Pinceau lieur](Plateau-et-cases#lier-les-cases) (du contrôleur vers chaque départ, un par joueur), dans les chunks chargés : sans départ lié, pas de partie. La Clé à molette sur le contrôleur ouvre aussi cet écran.
- Tant que sa partie est sur une étape de mini-jeu, le Contrôleur de Party garde son propre chunk chargé : le mini-jeu peut se terminer, payer les gains et ramener les joueurs même si tout le monde est loin ou dans une autre dimension. L'endroit du mini-jeu, lui, n'est pas gardé chargé.

## Magnéto de Party (Party Rewinder)

<img src="media/magneto.png" width="240">

- **Obtenir** :

  | | | |
  |---|---|---|
  | teinture bleue | sable | teinture rouge |
  | lingot d'or | fiole | lingot d'or |
  | lingot de fer | redstone | lingot de fer |
- **Utiliser** : un magnétophone à trois boutons sur le dessus, de gauche à droite vu de face : ⏮ **Précédent** (bleu), ↻ **Rejouer** (jaune), ⏭ **Suivant** (vert). Posé, il fait face à celui qui le pose.
  - **Clic droit sur un bouton** : choisit ce mode ; le bouton reste enfoncé et allumé. Ailleurs (la trappe, les côtés) ou accroupi : le mode suivant.
  - Au-dessus de la barre d'objets, le mode et ce qu'une impulsion ferait maintenant : « ↻ Rejouer : le tour de Bob », « ⏮ Précédent : 2 tours possibles », « ⏭ Suivant : passe le tour de Bob ».
  - **Impulsion de redstone** : le bouton s'enfonce et les bobines tournent (en arrière pour Précédent, en arrière puis lecture pour Rejouer, en avance rapide pour Suivant), avec le bruit de la bande. Une impulsion n'interrompt jamais rien : si elle ne peut rien faire maintenant, le magnéto tremble avec un clic d'échec.

  | Moment de la partie | ⏮ Précédent | ↻ Rejouer | ⏭ Suivant |
  |---|---|---|---|
  | Lancers d'ordre de jeu | retour au dernier tour joué | tout le monde relance | clos : qui n'a pas lancé joue en dernier |
  | Tour pas encore lancé (ou pion absent) | retour au tour d'avant | le tour est défait et recommence | tour passé |
  | Tour lancé, rien en cours | retour au tour d'avant | le tour est défait et recommence | rien : le tour finit seul |
  | Pion en route, dé qui roule, choix en cours, boutique ouverte | rien | rien | rien |
  | Antenne de Party qui retient la partie | retour au dernier tour joué | rien | relâchée |
  | Manche de chauffe | rien | l'entraînement recommence | la manche officielle commence |
  | Mini-jeu en cours | rien | la manche recommence (podiums vidés, sortie des tuyaux) | terminé avec les places des [podiums](#podiums), gains payés |
  | Tirage, compte à rebours, résultats du mini-jeu ; fin de partie | rien | rien | rien |
- **Revenir en arrière** (rejouer un tour, précédent) : la partie tient un journal de ses 12 dernières étapes (tours et mini-jeux), gardé avec le Contrôleur de Party (il survit à un redémarrage).
  - Le pion revient où il était, tourné pareil ; ce que le jeu a donné ou pris pendant le tour revient d'où il vient : pièces, étoiles, objets des cases et cartouches (Inventaire, Trichaudron, pot et nid, Mistigri, Frousseux…), achats en boutique et étoile achetée, power-ups utilisés et dés dépensés (repris au Stockage), clés de porte. Les cases reviennent comme avant : porte ouverte, compteur « à tour de rôle », piège posé, base du pot. L'étoile revient sur sa case.
  - **Précédent** défait le tour en cours et celui d'avant, puis rejoue celui d'avant ; chaque impulsion recule d'un tour de plus. Un mini-jeu passé entre les deux est sauté : ses gains sont repris.
  - **Rien n'est jamais dupliqué** : les objets sont d'abord repris là où ils sont allés, puis rendus à leur source, autant que repris. Ce qui a été utilisé, jeté, rangé ailleurs ou donné n'est pas rendu ; une source pleine garde le reste chez le joueur ; un joueur qui ne rend pas tout ce qu'il a gagné ne récupère rien de ce qu'il a payé (un objet acheté puis donné : le prix reste payé). Une ligne rouge courte par objet le dit dans le chat.
  - **Pas défait** : ce que le map maker ou les joueurs font eux-mêmes (redstone, commandes, Tirelire, coffres remplis à la main, hoppers).
  - Un joueur qui quitte la partie (ou un pion exclu) vide le journal : on ne peut plus revenir avant.
- **Ce qu'il pilote** :
  - **Lié au Pinceau lieur** à n'importe quel élément d'une partie : une case ou tout bloc du plateau qui tient une cartouche (la partie de ce plateau), le Contrôleur de Party, un Contrôleur de mini-jeu, un podium, un socle de mât ou un tuyau d'une page (le mini-jeu de cette page, joué par une partie ou en test), même très loin ou dans une autre dimension. Pinceau tenu : glisser du Magnéto à l'élément, ou d'une case / du Contrôleur de Party au Magnéto ; repasser efface le lien, annuler/rétablir du pinceau compris. Un seul élément à la fois. Pinceau en main, le lien se voit en pointillés jaunes.
  - Sinon, **lié à une page** : Page de mini-jeu en main, un clic sur le Magnéto le lie à cette page (un second clic le délie) ; il apparaît dans l'onglet « Résultats » de la page, et son étiquette « Lié : … » s'affiche quand on le regarde avec la Clé à molette ou une page en main. Il pilote le mini-jeu de cette page.
  - **Lié à rien, il ne fait rien** : une impulsion ne fait que le secouer (clic raté du distributeur), le comparateur reste à 0, et quand on le regarde, une petite plaque au-dessus de lui montre le Pinceau barré d'une croix rouge ; un clic sur un bouton dit « lié à aucune partie ».
- **Comparateur** : lit la phase de la partie pilotée, comme sur le Contrôleur de Party (0 aucune, 1 préparation, 2 tour, 3 mini-jeu, 4 antenne, 5 fin).

## Catalogue et pages de mini-jeux

<img src="media/partie-catalogue-et-page.png" width="240">

**Catalogue de mini-jeux**
- **Obtenir** (sans forme) : livre et plume + carte + horloge + disque « otherside ».
- **Utiliser** : clic droit dans le vide → 91 emplacements, **pages de mini-jeu uniquement**. Puis l'insérer dans le Contrôleur de Party.

**Page de mini-jeu**
- **Obtenir** : 4 pages.

  | | | |
  |---|---|---|
  | | papier | |
  | papier | [Cartouche](Plateau-et-cases#cartouches) | papier |
  | | papier | |
- **Tuyaux d'un mini-jeu** : page en main, clic sur l'embouchure d'un [[tuyau|Tuyaux]] pour le lier ou le délier : même son et même message que pour une cartouche, et les tuyaux liés brillent tant que la page est en main. Page (ou Clé à molette) en main, s'accroupir devant un tuyau ne fait pas entrer dedans. Un tuyau, un podium, un socle de mât ou un Magnéto de Party cassé (ou remplacé) est oublié par la page dès qu'on la tient en main. La couleur du tuyau donne son rôle :

  | Couleur du tuyau | Rôle |
  |---|---|
  | vert | Joueurs |
  | bleu | Équipe A |
  | rouge | Équipe B |
  | violet | Équipe C |
  | orange | Équipe D |
  | blanc ou verre | Spectateurs |
  | noir | Entrée |
  | jaune | Sortie |
- **Onglet « Tuyaux »** de l'éditeur, un tableau d'aiguillage : **on entre par une couleur, on sort par cette couleur**. À gauche, les [Tuyaux de mini-jeu](Tuyaux#tuyaux-de-mini-jeu) où la page est imprimée (clic : le repérer ; clic droit ou sa croix, deux fois : le délier, ce qui efface la page du tuyau), liés à un tronc ; du tronc part une embouchure et une flèche par rôle, à la couleur de ses tuyaux, vers la ligne de ce rôle (la flèche de la Sortie revient vers l'entrée). Survoler une ligne allume son chemin depuis les entrées. Chaque tuyau lié est une carte dans la ligne de son rôle (au-delà de deux, une pile « +N » s'ouvre au clic) ; glisser une carte vers une autre ligne change son rôle ; clic droit (ou sa croix) la délie ; clic pour repérer le tuyau : il clignote dans le monde pendant **5 s**. Le petit bouton carré de chaque ligne choisit comment ses tuyaux sont utilisés : « L'un après l'autre » ou « Au hasard ». En haut, ce qui manque aux formats cochés (les couleurs des tuyaux manquants) et le nombre de tuyaux liés (64 au plus).
- **Modes de jeu** (onglet « Modes de jeu » de l'éditeur) : une page liste ses modes de jeu.
  - **Équipes** : 2 à 4 camps ordonnés, chacun « de N à M » joueurs ou plus, tailles égales en option ; **Chacun pour soi** ; **Tous ensemble**.
  - Le nom et le pictogramme se composent tout seuls (« Duel », « 2 contre 2 », « 1 contre tous », « Équipes égales »…).
  - « + » (« Ajouter un mode de jeu ») ouvre une galerie de modes de jeu tout faits, ou un « Mode de jeu vide » ; chaque puce est un mode de jeu : clic pour le modifier (genre, joueurs « de … à … », « même taille », « + équipe »), × pour le retirer. Une puce signale le tuyau qui lui manque.
  - Le camp 1 sort par les tuyaux bleus (A), le 2 par les rouges (B), puis violets (C) et orange (D).
  - En partie, seule une page dont un mode de jeu convient aux équipes du plateau peut être tirée ; le plus précis est joué, en gardant l'ordre du plateau si possible. Pendant la manche, le nom de chaque joueur prend la couleur de son camp.
- **Zone du mini-jeu** : la zone appartient à la page. Dans l'éditeur, « Tracer la zone » ferme l'éditeur et met la page en main en mode tracé :
  - clic droit sur un bloc puis sur un autre pour les deux coins (**128 blocs** par côté au plus) ;
  - accroupi + molette en regardant une face pour la déplacer (Ctrl : ×4) ;
  - accroupi + clic droit dans le vide ou Échap pour finir.
  - **Options de la page** (désactivées par défaut) : « **Restaurer** » (une page avec une zone : remettre l'arène en état, voir [Zone de mini-jeu](#zone-de-mini-jeu)) et « **Aventure** » (les joueurs ne peuvent ni casser ni poser de blocs pendant la manche ; leur mode de jeu leur est rendu à la fin). Le Contrôleur de mini-jeu affiche l'option Aventure (« Mode aventure : oui / non »).
  - La taille s'affiche dans l'éditeur (« Zone : … », bouton « Effacer la zone ») et sur le [Contrôleur de mini-jeu](#contrôleur-de-mini-jeu). Toutes les copies liées partagent la zone. Voir [Zone de mini-jeu](#zone-de-mini-jeu).
- **Onglet « Résultats »** de l'éditeur : il liste ce qui termine le mini-jeu et donne les places : les [podiums](#podiums), les compteurs (socles de mât) et les [Magnétos de Party](#magnéto-de-party-party-rewinder) ; on les lie en cliquant dessus page en main (re-clic pour délier), et le « i » de l'onglet rappelle comment ; chaque podium et chaque compteur lié est une carte (clic : le repérer, clic droit : délier). Sans podium lié, le mini-jeu ne désigne aucun gagnant : tous les joueurs sont « participants ».
- **Jouer hors partie** : dans l'éditeur, le bouton « Tester » (ou « Jouer » sur le [Contrôleur de mini-jeu](#contrôleur-de-mini-jeu)) lance le mini-jeu tout de suite, sans Contrôleur de Party.
  - Jouent tous les joueurs à **10 blocs** ou moins d'un tuyau lié à la page, avec le rôle du tuyau le plus proche : vert = joueur, bleu / rouge / violet / orange = équipes A à D, blanc ou verre = spectateur ; les tuyaux Entrée et Sortie ne recrutent personne. Seuls les joueurs de la partie de celui qui lance sont pris (s'il n'est dans aucune partie, ceux qui n'en suivent aucune). Celui qui lance loin des tuyaux ne fait qu'observer.
  - Chaque joueur pris le lit dans le chat, avec un bouton **[Quitter le mini-jeu]** ; `/steveparty leave` (ou `/leave`) fait de même : il récupère ses affaires et revient là où il était, le mini-jeu continue sans lui (et s'arrête si plus aucun joueur ne reste).
  - Le mini-jeu se joue dans le mode de jeu qui convient au plus de joueurs.
  - Tout se passe comme dans une partie : podiums vidés, compteurs à 0, carte du mini-jeu, sortie par les tuyaux, podiums réservés aux joueurs, fin quand toutes les places sont prises, quand tout le monde est placé ou par un Magnéto de Party lié.
  - La carte de résultats indique ce que vaudrait chaque place, avec « Hors partie : gains non versés » : rien n'est payé, puis chacun revient où il était.
  - Le même bouton devient « Arrêter » : il ramène tout le monde aussitôt, sans carte de résultats.
  - Le bouton est grisé, avec la raison en infobulle (« Impossible de jouer : … »), si la page n'a pas ses tuyaux, si personne n'est près d'un tuyau, s'il manque des joueurs ou si une partie joue déjà ce mini-jeu.
- **Hors partie** : on entre dans le mini-jeu par un [Tuyau de mini-jeu](Tuyaux#tuyaux-de-mini-jeu) (en cuivre, en fer ou en or) programmé avec la page.
- **Éditeur** : clic droit page en main, dans le vide ou sur n'importe quel bloc sauf ceux que la page lie ou dans lesquels elle se range (tuyau, podium, socle de mât, Magnéto de Party, Contrôleur de mini-jeu) (onglets en intercalaires sur le bord droit, avec une icône ; leur nom, « Page », « Modes de jeu », « Tuyaux » ou « Résultats », s'affiche au survol).

  | Champ | Contenu |
  |---|---|
  | Titre | affiché par la roulette |
  | Description | but, règles, astuces. Elle s'écrit comme dans un traitement de texte : sélectionne du texte puis clique sur G, I ou une couleur de la palette (ou Ctrl+B / Ctrl+I) ; ce que tu tapes ensuite prend le même style, et le compteur indique les caractères affichés, **400** au maximum. |
  | Image | bouton « Choisir une image… » ou fichier PNG / JPEG déposé sur la fenêtre ; réduite à 640 × 360 au plus |
- Le contenu est gardé par le serveur. L'image apparaît dans l'infobulle de la page (inventaire, catalogue, Contrôleur de Party) et sur une grande carte à l'écran quand le mini-jeu est tiré, avec le compte à rebours, jusqu'au départ.
- **Copies liées** : bouton « Copier » (contre une feuille de papier), ou page + papier à l'établi → une copie liée (étiquette « [Copie liée] » dans l'infobulle) ; modifier une copie les modifie toutes. « Délier » en fait une page à part, avec le même contenu.
- Il faut pouvoir construire pour écrire sur une page (lecture seule en aventure et en spectateur). Les images sont enregistrées avec le nom de qui les a envoyées.
- **Astuces** : la roulette ne tire que les pages dont un mode de jeu convient aux équipes du moment et qui ont les tuyaux qu'il faut.

## Contrôleur de mini-jeu

- **Obtenir** : 1 contrôleur.

  | | | |
  |---|---|---|
  | papier | verre | torche de redstone |
  | lingot d'or | tuyau de mini-jeu (n'importe lequel) | lingot d'or |
  | lingot de fer | redstone | lingot de fer |
- **Utiliser** : posé dans l'arène, il reçoit la Page de son mini-jeu : clic avec la page pour l'installer, accroupi + clic à mains vides pour la reprendre. Une page n'a qu'un contrôleur.
- **Au pinceau** : avec le [[Pinceau lieur|Plateau-et-cases]], glisser du contrôleur vers une embouchure de tuyau, un podium, un socle de mât ou un Magnéto de Party les inscrit sur sa page, comme un clic page en main ; vers un Tuyau de mini-jeu, y imprime la page. Repasser efface le lien ; annuler/rétablir du pinceau compris. Sans page dans le contrôleur, un message le rappelle.
- **Télécommande** : accroupi + clic sur un Contrôleur de mini-jeu ou sur le Contrôleur de Party pour la lier (encore : délier) ; un clic n'importe où ouvre l'écran de ce contrôleur à distance, même dans une autre dimension (Jouer, Arrêter, Prêt…).
- Le bloc se tourne vers le joueur qui le pose et montre la page quand il en contient une (une petite feuille sur sa tête).
- **Lampe** : elle indique où en est son mini-jeu : **rouge** quand personne n'y joue, **orange** pendant la manche de chauffe d'une partie, **verte** quand il se joue pour de bon (manche officielle d'une partie, ou jeu hors partie).
- Son écran montre la fiche du mini-jeu, s'il peut être joué maintenant et avec qui,, et la taille de sa zone (tracée depuis la page).
- **Hors partie** : « Jouer » lance le mini-jeu avec les joueurs à 5 blocs ou moins de ses tuyaux, chacun dans le rôle du tuyau le plus proche. Les résultats s'affichent mais aucun gain n'est versé, et tout le monde revient à la fin. « Arrêter » ramène tout le monde immédiatement.
- **Redstone (hors partie)** : une impulsion (le contrôleur passe de non alimenté à alimenté) fait comme « Jouer », la suivante comme « Arrêter ». Garder le signal ou le couper ne fait rien. Sans page, ou si le mini-jeu ne peut pas être joué, rien ne se passe. Pendant qu'une partie joue son mini-jeu, la redstone est ignorée : seul le vote « Prêt » lance la manche officielle.
- **Comparateur** : il lit où en est son mini-jeu.

  | Signal | État |
  |---|---|
  | 0 | Personne n'y joue (ou pas de page) |
  | 1 | Manche de chauffe d'une partie |
  | 2 | Vraie manche d'une partie |
  | 3 | Joué hors partie (décompte et manche) |
  | 4 | Hors partie : résultats affichés, avant le retour des joueurs |

### Manche de chauffe

- En partie, un mini-jeu dont la page est dans un Contrôleur de mini-jeu commence par une **manche de chauffe** : même mini-jeu, mêmes équipes, résultats pour du beurre (« Manche de chauffe : gains non versés »). Elle recommence après chaque fin tant que tout le monde n'est pas prêt.
- **Prêt** : chaque joueur se dit prêt quand il veut, de n'importe où, avec la touche **Y** (« Mini-jeu : prêt », modifiable dans les commandes), le bouton **[Y] Prêt** du chat (donné au « Partez ! » de la première manche de chauffe), en tapant **Y** dans le chat, ou avec le bouton « Prêt » du contrôleur. En haut de l'écran, « Essai — [Y] Prêt 2/4 » et la liste des joueurs montrent qui est prêt.
- Dès que tous les joueurs connectés sont prêts, l'essai s'arrête, chacun ressort de son tuyau et la **manche officielle** commence : elle seule verse les gains.
- Le réglage « Manche de chauffe » du Contrôleur de Party (onglet Réglages : Activée / Désactivée) la désactive pour toute la partie.

### Zone de mini-jeu

Quand la page a une zone et l'option **« Restaurer »** cochée, chaque manche du mini-jeu (hors partie, manche de chauffe ou manche officielle) se joue **à part dans cette zone**, et l'arène est remise comme avant, sans Contrôleur de mini-jeu, si le serveur l'autorise (`miniGameBubble`).

- La remise en état ne s'active que pour une **manche lancée** (en partie, ou « Jouer » / « Tester » hors partie) : entrer dans une arène hors manche, à pied ou par un tuyau de mini-jeu, ne crée aucune bulle ; on y garde son inventaire et rien n'est remis en état.

- **Inventaire de manche** : au départ, les joueurs envoyés dans l'arène laissent leur inventaire, leur coffre de l'Ender et leur expérience à l'entrée et jouent avec un inventaire de manche, vide.
- **Fin de manche** : dès que les résultats sont lus sur les podiums, ou que la manche est arrêtée, chacun retrouve ce qui lui appartient et l'arène est remise telle qu'elle a été construite : blocs, conteneurs, créatures, objets au sol. Les gains d'une partie sont versés ensuite, dans le vrai inventaire.
- Entre deux manches de chauffe et avant la manche officielle, la zone est remise en état ; si cela prend un instant, un message l'indique.
- **Pendant une manche** : rien ne traverse la limite de la zone (objets, créatures, eau, feu, explosions, pistons, entonnoirs ; les portails de la zone ne mènent nulle part), les autres joueurs n'y entrent pas, et les spectateurs ne peuvent rien ramasser, jeter ni utiliser, sauf le Contrôleur (vote « Prêt ») et les podiums.
- **Zone refusée** (trop grande pour le serveur, occupée, trop de conteneurs ou d'entités) : hors partie, le mini-jeu ne démarre pas et le Contrôleur dit pourquoi ; en partie, la manche se joue sans protection et les joueurs en sont prévenus.
- Pendant une manche, ni la page ni ses options ne peuvent être changées.
- Le serveur peut désactiver cette protection (`miniGameBubble` dans `config/steveparty.json`, qui contient aussi les limites).

**Sécurité de la zone.**

- À la fin d'une manche, les joueurs sont déposés juste hors de la zone pendant sa remise en état, puis ramenés à leur place. Une sortie ne ramène jamais dans la zone qu'on quitte.
- Un joueur qui, au moment de la paie, joue ailleurs avec un inventaire de manche n'est pas payé : le stockage garde ses gains.
- Pendant une manche, vos effets de potion sont mis en pause et votre point d'apparition est conservé : vous les retrouvez à la sortie, et ni les effets obtenus pendant la manche ni un lit utilisé dans l'arène ne vous suivent.
- Si une manche se termine pendant que vous êtes sur l'écran de mort, vous récupérez inventaire et expérience en réapparaissant, même si vous vous déconnectez entre-temps.
- Rien ne traverse la bordure : ni dégâts, ni explosions, ni flèches, ni potions, ni effets.
- Les objets restés dans une fenêtre ouverte (établi, enclume…) quand on vous rend votre inventaire disparaissent avec la manche.
- Mort hors de la zone, vous ne lâchez aucune expérience de la manche.
- Spectateur ou sorti de la zone, vous pouvez encore utiliser le Contrôleur de mini-jeu et les podiums, mais l'objet en main ne fait rien.
- Les pions et le Contrôleur de Party d'une partie en cours dans la zone sont intouchables pendant la manche.
- Le coffre des gains ou le stock d'un marchand ne sont jamais atteints à travers la bordure d'une zone en manche ou en remise en état.
- Un objet interdit l'est aussi caché dans une boîte de Shulker, un sac ou un catalogue.

**Blocs, objets et entités interdits dans les zones (serveur).** Sur un serveur moddé, certains blocs font passer des objets ou des créatures à travers la limite d'une zone sans que la protection le voie (stockage à distance, téléporteurs, tuyaux d'objets).

- **Les interdire**, de deux façons qui s'additionnent :
  - le tag `steveparty:zone_forbidden` (un tag de blocs, un d'objets, un de types d'entités, modifiables par data pack) ;
  - les listes `miniGameBubbleForbiddenBlocks`, `miniGameBubbleForbiddenItems` et `miniGameBubbleForbiddenEntities` de `config/steveparty.json`.
- Chaque entrée est un identifiant (`modid:nom`), un tag (`#namespace:tag`) ou un mod entier (`modid:*`).
- Le tag de blocs contient d'origine les blocs de stockage à distance et de téléportation de quelques mods courants (AE2, Refined Storage, Ender Storage, Mekanism, Pipez, Sophisticated Storage, Integrated Dynamics).
- Une zone qui contient un bloc ou une entité interdit ne lance pas de manche protégée : hors partie, le mini-jeu ne démarre pas et le Contrôleur indique le bloc et sa position ; en partie, la manche se joue sans protection et les joueurs en sont prévenus.
- Pendant une manche, aucun bloc interdit ne peut être posé dans la zone, aucune entité interdite ne peut y apparaître, et les joueurs de la manche ne peuvent ni ramasser, ni utiliser, ni sortir d'un conteneur un objet interdit.
- Les listes du fichier de configuration sont lues au démarrage du serveur ; les tags suivent le rechargement des data packs.

## Interface de Party

Pendant une partie, l'interface s'affiche pour les joueurs qui la suivent. Elle a trois éléments : la **bande des tours** (en haut au centre), l'**annonce** (juste dessous, elle suit la bande) et le **tableau des scores** (au milieu à droite).

- **Bande des tours** : l'étape en cours en grand, puis les suivantes : les tours des pions en chevrons, les mini-jeux et évènements en médaillons, le prochain mini-jeu toujours visible, « +N » pour les manches restantes. Sous la bande, une bulle « toi » marque ton prochain tour (« toi dans N » sous « +N » quand ce tour est caché), sauf si tous les pions sont les tiens (en solo) ; à ton tour, un « à toi ! » animé apparaît sous l'étape en cours.
- **Tableau des scores** : classe les pions par étoiles puis pièces, avec les objets Étoile et Pièce de la partie en tête de colonne et le nom de chaque pion. Ta propre ligne a un contour doré. La colonne des rangs n'apparaît que lorsque quelqu'un a des étoiles ou des pièces. Au-delà de 8 pions : les 3 premiers, ta ligne avec tes voisins, et le dernier. Un pion renommé pendant la partie (étiquette) montre aussitôt son nouveau nom.
  - Quand le classement change, les lignes glissent jusqu'à leur nouvelle place, et un nombre qui change fait un petit saut.
- **Annonce** : ce qui se passe, à qui de jouer, compteur ; à ton tour, seulement l'action (« Lance le dé ! »).
- **Disposer** : on place chaque élément où l'on veut avec la touche **M** (« Configurer l'interface de Party ») ou la commande **/partyhud** : chacun s'ancre à l'un des neuf points de l'écran (coins, milieux des bords, centre) et grandit depuis ce point. La touche **H** masque ou affiche toute l'interface.
- Ils s'écartent des barres de boss et des effets, disparaissent avec **F1**, et la disposition est gardée dans `config/steveparty-hud.json`.
- **Quelle partie ?** Pendant une partie, l'écran de disposition (**M**) montre sous son titre où est son Contrôleur de Party (`x, y, z · distance`, ou sa dimension s'il est ailleurs) et un bouton **Quitter la partie** (deux clics). Au début de la partie, et à chaque connexion tant qu'elle dure, le chat rappelle « Partie en cours : Contrôleur de Party en x, y, z. **[Quitter la partie]** ».
- Une partie qui n'existe plus (finie, ou son Contrôleur de Party cassé pendant ton absence) ne laisse pas d'interface : elle s'efface à la connexion.

### Faisceau sur le pion

Un faisceau de lumière, comme celui de l'[étoile](Etoiles) mais plus fin et **à la couleur du pion** (celle donnée par la [Baguette de pions](Pions#baguette-de-pions-tokenizer-wand), sinon celle de son nom, sinon blanc), monte au-dessus d'un pion pour montrer à tous qui on attend. Il suit le pion quand il se déplace, apparaît et s'efface en fondu, et se voit de loin, par-dessus les cases et l'eau.

- **Un choix à faire** : tant que le joueur du pion doit décider, du moment où on lui demande jusqu'à ce qu'il ait choisi : le dé de l'ordre de jeu, le dé de son tour (il peut d'abord utiliser un power-up), une fourche, une boutique ou un arrêt boutique, l'achat de l'étoile, une porte à clé, les têtes du [Trichaudron](Trichaudron), et toute fenêtre de choix (dé Chance ou Choix, relancer ou garder, pion à échanger, cible d'un power-up, victime du [Frousseux](Frousseux)…).
- **Une arrivée** : quand un pion s'arrête sur une case, environ **4 s**.
- Rien hors partie ; tous les faisceaux disparaissent à la fin de la partie.

## Boucle de partie pilotée par redstone

<img src="media/partie-cartes.png" width="460" alt="Cartes de Party : Tour de jeu, Mini-jeu, Évènement, Répéter, Début de séquence">

**Cartes de Party** (onglet « Programme » du Contrôleur de Party) : le programme d'une partie se lit de gauche à droite.

| Carte | Plot en plastique de la recette | Effet |
|---|---|---|
| Tour de jeu | bleu | chaque pion joue une fois |
| Mini-jeu | vert clair | un mini-jeu du catalogue |
| Évènement | orange | un **temps mort** : fait capter les Antennes de Party réglées sur Évènement (canal = taille de la pile) ; clic droit sur l'embouchure de [[tuyaux|Tuyaux]] avec la carte pour les lier (8 au plus, re-clic : délié) : les joueurs en sortent ; clic droit en l'air : son **sablier** (aucun, 0:30, 1:00, 2:00, 5:00). Fin au sablier, par une Antenne de Party en attente ou un Magnéto de Party, puis chacun revient (voir [Case Évènement](Plateau-et-cases#case-évènement)). Shift sur la carte l'explique |
| Répéter | violet | rejoue, autant de fois qu'il y a de cartes dans sa pile, les cartes placées entre la carte Début de séquence la plus proche à sa gauche et elle-même ; sans Début de séquence, elle reprend depuis la carte Répéter précédente ou le début du programme |
| Début de séquence | rose | la carte Répéter suivante reprend d'ici ; sans Répéter après elle, elle ne change rien |
| Fin | jaune | ne joue aucune étape (la fin vient toujours en dernier) ; clic droit sur l'embouchure d'un [[tuyau|Tuyaux]] avec la carte pour la lier (re-clic : déliée) : à la fin de la partie, les joueurs **sortent de ce tuyau** |

- **Obtenir** (sans forme) : un [plot en plastique](Plastique) de la couleur de la carte + papier + redstone → **4 cartes**.
- On peut enchaîner plusieurs boucles indépendantes, par exemple : Début de séquence, Tour de jeu, Répéter ×3, Début de séquence, Mini-jeu, Répéter ×2.
- Sans carte, la partie enchaîne le nombre de manches réglé, chacun suivi d'un mini-jeu.

### Antenne de Party

- **Obtenir** : 1 antenne. Le parachute fait la parabole, la torche de redstone le récepteur, le paratonnerre le mât, sur la plaque redstone.

  | | | |
  |---|---|---|
  | torche de redstone | [parachute](Bulleur#parachute) | |
  | | paratonnerre | |
  | lingot de fer | redstone | lingot de fer |
- **Régler** : clic droit avec la [Clé à molette](Plateau-et-cases#clé-à-molette). L'écran montre tous les moments d'un coup, une rangée par famille (sa couleur à gauche et dans ses boutons, l'objet du moment dans chaque bouton) ; un clic choisit. Dessous : le dernier moment entendu (sa valeur, il y a combien de temps ; barrée si le filtre l'a écartée), puis impulsion ou attente, le filtre et ▶ (une impulsion de test, jamais pendant une partie). Chaque bouton a son infobulle.
- **Main vide** : rien ne change (lire une antenne ne la dérègle pas) ; elle dit qu'elle se règle à la Clé et clignote.
- **Pendant une partie**, seuls celui qui l'a posée, les joueurs en créatif et les opérateurs la règlent.
- **Sortie** : une impulsion de 15 quand elle capte son moment ; son **comparateur** donne une valeur liée au moment (au-delà de 15 : 15) :

  | Famille | Moment | Comparateur | Attente | Hors partie |
  |---|---|---|---|---|
  | Partie (or) | La partie commence | nombre de joueurs | oui | non |
  | | Une des 3 dernières manches commence | manches restantes, celle-ci comprise (sonne au début des 3 dernières : 3, 2, 1) | oui | non |
  | | La partie se termine | nombre de joueurs | oui | non |
  | | Le Magnéto ramène la partie en arrière | tours annulés | non | non |
  | Manches et tours (cyan) | Une manche commence | numéro de manche | oui | non |
  | | Un tour commence | rang du joueur dans l'ordre | oui | non |
  | | Un dé est lancé | valeur du dé | non | oui |
  | | Un pion arrive à un carrefour | nombre de chemins | non | oui |
  | | Un pion choisit son chemin au carrefour | 1 nord, 2 est, 3 sud, 4 ouest | non | oui |
  | | Un pion s'arrête sur une case | rôle de la case, comme l'[Aiguilleur de cases](Plateau-et-cases#aiguilleur-de-cases) | non | oui |
  | | Un tour se termine | rang du joueur dans l'ordre | oui | oui |
  | Pièces et étoiles (vert) | Un joueur gagne / perd des pièces | combien | non | non |
  | | Un joueur gagne une Party Star | Party Stars du joueur | non | non |
  | | La Party Star change de case | numéro de sa case Étoile | non | non |
  | | Le leader change | son rang dans l'ordre | non | non |
  | Évènements (violet) | Un évènement se déclenche (carte ou case) | canal des antennes | oui | non |
  | | Un évènement se termine | canal des antennes | oui | non |
  | Mini-jeux (orange) | La roulette tire un mini-jeu | 1 chacun pour soi, sinon le nombre d'équipes | oui | non |
  | | La manche de chauffe commence | nombre de joueurs | oui | oui |
  | | Le vrai mini-jeu commence | nombre de joueurs | oui | oui |
  | | Le mini-jeu se termine | nombre de gagnants (0 : personne) | oui | oui |
- **Filtre** : toutes les valeurs, ou seulement `=`, `≥` ou `≤` à un nombre (0 à 15) : elle ne sonne que pour celles-là.
- **Attente** : la partie s'arrête à ce moment jusqu'à ce que **chaque** antenne en attente qui a sonné reçoive un signal redstone. Casser (ou décharger) une antenne en attente la relâche ; le pulse Suivant d'un [Magnéto de Party](#magnéto-de-party-party-rewinder) passe outre. Pendant l'attente, son récepteur clignote.
- **Copier** : ses réglages (moment, filtre et lien) se copient d'une antenne à l'autre à la Clé, jamais le mode attente.
- **Liée au [Pinceau lieur](Plateau-et-cases#lier-les-cases)** à n'importe quel élément d'une partie, comme le [Magnéto de Party](#magnéto-de-party-party-rewinder) : une case ou tout bloc du plateau qui tient une cartouche (la partie de ce plateau), le Contrôleur de Party, un Contrôleur de mini-jeu, un podium, un socle de mât ou un tuyau d'une page, même très loin. Pinceau tenu : glisser du bloc à l'élément (ou l'inverse) ; repasser efface le lien. Pinceau en main, le lien se voit en pointillés jaunes. Elle écoute cette partie. **Pas liée, elle n'entend rien** : son écran (au bout de la ligne « dernier moment entendu », au survol : « Liée à aucune partie : relie-la au Pinceau lieur ») et sa bulle, Clé à molette en main, montrent le Pinceau barré d'une croix rouge.
- Sa tête se tourne vers ce à quoi elle est liée ; pas liée, elle balaie lentement de gauche à droite et son récepteur est éteint. Son récepteur brille de la couleur de la famille de son moment ; quand elle capte son moment, il flashe en blanc, sa parabole pulse et elle émet un petit bip.
- **Clé à molette en main** : au-dessus de chaque antenne à moins de 16 blocs, une bulle montre son moment (l'objet, bordé de la couleur de la famille), son filtre et un sablier si elle attend.
- **Hors partie**, elle n'entend que les moments marqués « Hors partie », et seulement **par son lien**, jamais à distance : liée à un plateau (une case, le Contrôleur de Party...) dont la partie ne tourne pas, les pions libres qui s'y déplacent (« Un tour se termine » : valeur 1) ; liée à un mini-jeu (son Contrôleur de mini-jeu, un podium, un tuyau...), ses parties jouées hors partie (« Jouer » ou « Tester ») : « La manche de chauffe commence » quand elle est lancée, « Le vrai mini-jeu commence » quand les joueurs sortent des tuyaux, « Le mini-jeu se termine » aux résultats. Pas liée, rien. Hors partie, elle n'attend jamais : il n'y a pas de partie à arrêter.

### Podiums

Les podiums retiennent **qui a gagné** un mini-jeu : plus la colonne est haute, meilleure est la place. Deux familles :

- les **podiums classiques** (**d'or**, **de fer**, **de cuivre**) : on les prend d'un clic droit ou en s'accroupissant dessus ;
- le **podium redstone** (tapis rouge) : une impulsion de redstone y place le joueur le plus proche ; un clic ne le prend pas. Une teinture cliquée sur son tapis (le dessus ou la bande du haut) teint le tapis de toute la colonne.

Une colonne qui mélange les deux familles répond aux deux.

- **Obtenir** :
  - Podium redstone : `RRR` / `QQQ` (R = redstone, Q = bloc de quartz) → 2.
  - Podium d'or / de fer / de cuivre : `MMM` / `QQQ` (M = lingot d'or / de fer / de cuivre, Q = bloc de quartz) → 2.
- **Poser** : un podium se pose comme une dalle ; en poser un second dessus en fait un bloc plein, et on peut en empiler davantage. Les podiums empilés forment **une seule colonne**. Un podium plein, une fois cassé, rend deux dalles.
- **Groupe** : les colonnes qui se touchent côte à côte forment un groupe. Les colonnes liées à la même [Page de mini-jeu](#catalogue-et-pages-de-mini-jeux) (page en main, clic sur le podium) rejoignent le groupe, même de loin (**64 colonnes** au plus).
- **Places** : la colonne la plus haute = 1re place, la hauteur suivante = 2e, etc.
- **Même hauteur** : pendant un mini-jeu lié par une page, les podiums de même hauteur forment **une seule place**. En prendre un prend toute la place : un joueur seul y apparaît sur la colonne qu'il a prise, une équipe s'y répartit à raison d'un membre par colonne (les membres en trop sont nommés sur la dernière). Refaire le geste sur l'une de ses colonnes libère toute la place. Hors mini-jeu, chaque colonne reste indépendante.
- **Prendre un podium classique** : s'accroupir dessus ou clic droit, selon son mode (voir ci-dessous). Recommencer sur son propre podium = le quitter. Un podium occupé peut être pris. Un podium par joueur (par équipe en jeu par équipes). Une mini-figurine à la peau du joueur, avec une étiquette, s'affiche dessus. Pendant le mini-jeu d'une partie, seuls ses participants peuvent en prendre un.
- **Mode** : la [Clé à molette](Plateau-et-cases#clé-à-molette) (clic droit sur le podium) change ce que fait le podium. Un podium classique a les trois premiers modes, un podium redstone les cinq (pour lui, c'est l'impulsion dans n'importe quel bloc de la colonne qui agit, pour le joueur le plus proche) :

  | Mode | Clic (classique) ou impulsion (redstone) |
  |---|---|
  | ce podium (défaut) | le joueur prend ce podium |
  | meilleure place libre | le joueur (pas encore placé) prend la plus haute place libre du groupe |
  | dernière place libre | le joueur (pas encore placé) prend la plus basse place libre : le groupe se remplit **par le bas** (le premier éliminé finit dernier) |
  | vider (redstone) | vide ce podium |
  | réinitialiser (redstone) | réinitialise tout le groupe |
- Accroupi + clic droit avec la Clé : [copie son mode](Plateau-et-cases#copier-les-réglages), puis le colle sur d'autres podiums.
- Changer de mode le montre pendant quelques secondes : la colonne concernée s'entoure d'un cadre de couleur et une **statue de Steve** y prend la pose, là où le joueur irait (tout le groupe s'encadre pour « réinitialiser »).
- Comparateur : **15** tant que le podium est occupé.
- **Compteur** : un [socle de Mât d'arrivée](Mat-d-arrivee) qui touche un podium, ou lié avec la page, est le compteur du groupe ; avec le réglage « But : par joueur » de son mât, chaque joueur qui atteint le but prend la plus haute place libre.
- **Réinitialiser** (ne touche jamais aux monnaies) : automatique à chaque départ de mini-jeu ; socle de mât en mode « Signal arrière : remise à zéro » ; `/steveparty podium reset` (groupe le plus proche à 48 blocs, opérateur) ; impulsion sur un podium réglé sur vider / réinitialiser.
- **Bannière** : une colonne de podiums forme un seul bloc visuel : la plaque colorée n'apparaît qu'au sommet, le socle qu'au pied, et la banderole pend depuis le sommet sur un bloc de hauteur dès que la colonne fait au moins un bloc et demi (bloc plein + dalle) ; une dalle seule n'a qu'une étiquette. On la marque avec le [[Marteau à pochoirs|Panneaux-et-pochoirs]], ou avec un pochoir et une teinture (un dans chaque main) ; une éponge mouillée l'efface.

**Exemple « 10 sauts »** : socle de mât avec la source « Un critère du tableau des scores » `minecraft.custom:minecraft.jump`, mât réglé « au moins 10 » + « But : par joueur », et un escalier de podiums contre le socle : bloc plein + dalle (1er), bloc plein (2e), dalle (3e).

### Tirelire

La Tirelire est un cochon en céramique aux proportions du cochon de Minecraft, avec une fente à pièces sur le dos ; elle regarde vers le joueur qui la pose. Quand elle paie, elle grogne de contentement, les objets jaillissent de la fente et autour de chaque joueur payé, et ce qu'il a reçu (« +5 », en vert) ou payé (« -20 », en rouge) flotte au-dessus du cochon et de sa tête ; quand elle ne peut rien faire, grognement déçu et petit nuage au groin.

- **Obtenir** : 1 tirelire.

  | | | |
  |---|---|---|
  | | pépite d'or | |
  | bloc de plastique rose | coffre | bloc de plastique rose |
  | lingot de fer | redstone | lingot de fer |
- **Utiliser** : à chaque impulsion redstone, applique sa [Cartouche Bonus / Malus](Plateau-et-cases#cartouche-bonus--malus) : donne les objets des coffres liés, prend au joueur les objets marqués négatifs. Sans coffre lié, elle puise dans le stockage de sa partie (celle de son lien).
- **Menu** (clic droit main vide, ou à la Clé à molette) : l'emplacement de la cartouche (vide, il montre en transparence la Cartouche Bonus / Malus attendue) et un bouton par cible (le nom au survol) ; à droite, le [menu de la cartouche](Plateau-et-cases#cartouches) insérée, pour régler sur place ce qui est donné ou pris :
  - dé : le **joueur du tour**. Entre deux tours, celui qui vient de jouer : une antenne « fin de tour » branchée à la tirelire paie le joueur dont le tour se termine, une antenne « début de tour » celui qui commence ; pendant un mini-jeu ou un évènement, le dernier à avoir joué. Hors partie : le joueur le plus proche ;
  - podium d'or : les **gagnants du dernier mini-jeu** de la partie (personne avant le premier mini-jeu) ;
  - Contrôleur de Party : **tous les joueurs de la partie** (hors partie : tous les joueurs à 8 blocs) ;
  - boussole : le **joueur le plus proche** (à 8 blocs, spectateurs exclus).
- **La regarder** : un petit panneau doré au-dessus montre (pas liée : d'abord le Pinceau lieur barré d'une croix rouge) sa cible et ce que donne sa cartouche (« +N » en vert) ou ce qu'elle prend (« -N » en rouge), un « / » entre les objets quand un seul passe à la fois (aléatoire ou à tour de rôle).
- En mode « tous les objets », c'est tout ou rien : de quoi vendre une étoile contre des pièces.
- Comparateur : **15** si la dernière impulsion a réussi.
- **Liée au [Pinceau lieur](Plateau-et-cases#lier-les-cases)** à n'importe quel élément d'une partie, comme le [Magnéto de Party](#magnéto-de-party-party-rewinder) : une case ou tout bloc du plateau qui tient une cartouche (la partie de ce plateau), le Contrôleur de Party, un Contrôleur de mini-jeu, un podium, un socle de mât ou un tuyau d'une page, même très loin. Pinceau tenu : glisser du bloc à l'élément (ou l'inverse) ; repasser efface le lien. Pinceau en main, le lien se voit en pointillés jaunes. Elle agit sur cette partie, et seulement elle. **Pas liée, elle ne fait rien** : une impulsion ne donne que le grognement déçu, le comparateur reste à 0 ; son panneau et son menu montrent le Pinceau barré d'une croix rouge (au survol, dans le menu : « Liée à aucune partie : relie-la au Pinceau lieur »). Liée à un plateau où aucune partie ne tourne, elle sert les joueurs autour d'elle (le joueur « le plus proche » : à 8 blocs).

## Les étapes

<img src="media/partie-lancer-de-des.jpg" width="320">

| # | Étape | Ce qui se passe | Fin de l'étape |
|---|---|---|---|
| 1 | Démarrage | Les pions **posés sur la case de départ à laquelle ils sont liés** entrent en jeu (une case encore liée à un pion parti ou disparu n'ajoute personne) ; leurs propriétaires suivent la partie. Deux pions de couleurs identiques ou trop proches : le second prend une autre couleur, libre. Chat : « Le jeu a commencé ! » | automatique |
| 2 | Lancers de départ | Chaque propriétaire lance un [dé](Des) par pion, un seul lancer chacun. Ordre = lancer le plus haut d'abord (égalité : ordre précédent ; pion sans lancer : dernier). | quand tous les pions dont le propriétaire est connecté ont lancé |
| 3 | Préparation | Crée la suite de la partie : les [cartes](#boucle-de-partie-pilotée-par-redstone) de l'onglet Programme, ou sans carte les **manches** réglées (un tour par pion puis un mini-jeu), et la fin. « La fête peut commencer. » | 1 s après |
| 4 | Tour d'un pion | Seul ce pion peut bouger. Son propriétaire lance un dé, un seul ([un seul lancer](Des#lancer)), le pion avance (voir [Plateau et cases](Plateau-et-cases)). | quand le pion **finit** ses pas sur une case (le rôle de la case s'applique d'abord) |
| 5 | Mini-jeu | Tirage des équipes et du mini-jeu (voir ci-dessous), puis départ des joueurs par les tuyaux. | [Podiums](#podiums) ou Magnéto de Party (voir « Fin du mini-jeu et gains ») |
| 6 | Fin | « La partie est terminée ! » Une carte « Fin de la partie » en haut de l'écran (12 s) et le chat donnent le classement : une place par joueur, avec ses pièces et ses étoiles ; les étoiles d'abord, puis les pièces, puis le meilleur dé de départ. Les pions sont libérés. | un nouveau front redstone relance une partie |

### Fin de la partie

- **Podiums** liés au Contrôleur de Party avec le [[Pinceau|Plateau-et-cases#lier-les-cases]] : les meilleurs pions y montent, un par colonne, le 1er sur la plus haute, tournés vers l'avant. Au-dessus, un **panneau doré « Fin de la partie »** donne le classement (place, nom, étoiles, pièces), jusqu'au lancement de la partie suivante ; il se voit jusqu'à 64 blocs.
- **Cases Arrivée** liées au Contrôleur de Party : les pions suivants s'y rassemblent (à plusieurs sur une case : en petit, ils tournent lentement).
- Les autres pions **retournent sur leur case de départ** (ci-dessous). Un pion rassemblé sur un podium ou une case Arrivée **joue quand même la partie suivante** depuis sa case de départ, où il est replacé, à sa taille ; repris à la main (à plus de 2,5 blocs), il n'est plus rassemblé.
- **Carte Fin** dans le programme, liée à un tuyau : les joueurs sortent de ce tuyau.
- Chaque partie retient ce que fait chaque joueur (pièces et étoiles au fil des tours, cases où il s'arrête, dés, objets utilisés, mini-jeux gagnés et perdus, cases parcourues), pour un futur bilan de fin de partie ; rien ne l'affiche encore.

**Retour des pions** : à la fin de la partie, chaque pion est libéré et retourne sur **sa** case de départ (celle d'où il est parti), immobile, avec un petit nuage de fumée là où il part et là où il arrive. Il descend de ce qu'il chevauchait (tuyau…) et ce qui le chevauche vient avec lui ; son déplacement en cours est oublié. Un pion dont la case de départ a disparu (cassée ou devenue une autre case) reste où il est. Un pion ou une case de départ dans un chunk non chargé : le pion y retourne dès que les deux sont chargés.

**Arrêter la partie** : le bouton « Arrêter la partie » de l'onglet État (deux clics), la commande `/steveparty party stop <x y z>` ou un Contrôleur de Party cassé terminent la partie aussitôt, sans gagnant : l'étape en cours s'arrête (un mini-jeu ramène ses joueurs sans gains), les spectacles des cases en cours (Glandouille, Frousseux, Mistigri) s'interrompent et les pions retournent sur leurs cases de départ comme ci-dessus.

**Quitter la partie** : `/steveparty leave`, le **[Quitter la partie]** du chat ou le bouton de l'écran **M**, de n'importe où, même si le Contrôleur de Party est loin ou dans un chunk non chargé. Tu ne suis plus la partie (son interface disparaît) et chacun de tes pions (ceux dont tu es le propriétaire ou que tes tours nomment) en sort comme à la fin : ses dés rendus, son magasin et son choix d'étoile annulés, ses tours suivants retirés, libéré et renvoyé sur sa case de départ. Si c'était ton tour, le joueur suivant joue aussitôt ; pendant les lancers de l'ordre de jeu, la partie part sans toi dès que les autres ont lancé ; pendant un mini-jeu, tu récupères ce que tu possèdes et reviens là où tu étais (de même pour un mini-jeu joué hors partie). Tu **gardes** tes Pièces, Étoiles et power-ups : rien n'est pris ni donné. Tout le monde est prévenu (« X a quitté la partie »). Si le dernier joueur part, la partie se termine comme si elle était arrêtée.

Un joueur dont un pion est dans la partie mais qui était absent à son lancement la suit dès qu'il se connecte.

**Équipes du mini-jeu** (d'après la case où se trouve chaque pion)
- **Équipe A** : les joueurs dont le pion est sur une case positive ; **Équipe B** : ceux sur une case négative, quel que soit leur nombre (1 contre 3 compris). Les joueurs sur une case neutre vont dans l'une ou l'autre.
- À trois ou quatre joueurs, un mini-jeu à 3 ou 4 équipes se joue à un joueur par équipe.
- Seules les pages dont un mode de jeu convient à ces équipes (et dont les tuyaux les accueillent) sont gardées ; le mode de jeu le plus précis est joué, en gardant l'ordre du plateau si possible.
- Roulette de 12 à 19 titres de pages dans la barre d'action, puis le mini-jeu choisi en titre, avec la carte de sa page (image, compte à rebours).
- Pas de catalogue, catalogue vide ou aucune page compatible : l'étape est passée.
- Une [case Mini-jeu](Plateau-et-cases#case-mini-jeu) lance aussi un mini-jeu, juste après le tour du pion qui s'y arrête : ses équipes suivent son mode (VS : ce joueur contre les autres ; chacun pour soi ; ou au choix de ce joueur).
- **Départ** : après la roulette et le compte à rebours de **3 s**, tous les joueurs sortent en même temps d'un tuyau de leur rôle (plusieurs joueurs par tuyau compris) ; s'il y en a plusieurs, ils sont répartis dans l'ordre des tours et dans l'ordre où les tuyaux ont été liés. Le public sort par les tuyaux Spectateurs. En sortant, chacun regarde dans le sens du tuyau : celui de l'embouchure si elle est sur le côté, celui du tuyau avant qu'il ne monte pour une embouchure vers le haut.
- **Début du mini-jeu** : les joueurs restent figés (ni marcher, ni sauter, ni frapper, ni utiliser) :
  - le chat des joueurs et du public reçoit « Mini-jeu : … », puis la description **phrase par phrase**, chacune laissée le temps d'être lue (2 à 8 s selon sa longueur) ;
  - **Prêt** : chaque joueur peut dire qu'il a compris, avec la touche **Y**, le bouton **[Y] Prêt** du chat ou en tapant **Y** dans le chat (ce « Y » n'est pas envoyé aux autres). En haut de l'écran, « [Y] Prêt 1/3 ». Dès que tous sont prêts, le reste de la description s'affiche d'un coup ;
  - puis un décompte discret de **5 s** (les chiffres en sous-titre, l'arène reste visible) et « Partez ! ».
  - Une manche qui recommence (manche de chauffe, manche officielle après l'essai, manche rejouée) n'a que le décompte. En [partie rapide](#contrôleur-de-party) : description d'un bloc, sans vote, décompte de **3 s**.
- **Encart du mini-jeu** : tant qu'un joueur est dans une manche (en partie ou hors partie), l'interface de Party (frise, classement) laisse place, en haut de l'écran, à un encart : le nom du mini-jeu, son objectif (la première phrase de sa description), son équipe (sa couleur ; « Spectateur » pour le public) et le type (« Chacun pour soi », « Tous ensemble », « 2 contre 2 »…).
- **Fin du mini-jeu et gains** : le mini-jeu se termine quand toutes les places sont prises, quand tous les joueurs (ou équipes) en ont une, ou par un [Magnéto de Party](#magnéto-de-party-party-rewinder). Les joueurs sans place sont « participants ». Une carte « Résultats » s'affiche pour les joueurs du mini-jeu et ceux de la partie (pas pour les autres joueurs proches), et les [gains](#contrôleur-de-party) sont payés.
- **Retour** : 5 s plus tard, tout le monde revient là où il était. Pendant une manche, les tuyaux liés à la page sont fermés à ses joueurs et spectateurs : la fin de la manche les ramène où ils étaient. Hors manche, un tuyau lié ramène par le dernier Tuyau de mini-jeu emprunté s'il est programmé avec cette page et à portée (cuivre 100 blocs, fer la dimension, or partout), sinon par le plus proche à portée, en sortant par l'embouchure de la même couleur ; sans Tuyau de mini-jeu à portée, c'est un tuyau ordinaire. Un joueur mort ou déconnecté pendant la manche est remis en état et ramené à sa place à son retour.
- **Déconnexion** : si tu quittes le serveur pendant un mini-jeu, tu es ramené là où tu étais avant le mini-jeu dès ta reconnexion, même après un redémarrage du serveur, avec ton inventaire. Si tu te reconnectes mort, tu es ramené après ta réapparition.

**Pion absent** (non chargé, mort, ou propriétaire déconnecté)
- Son tour l'attend **60 s** (rappel toutes les 5 s) ; s'il revient à temps, le tour se joue.
- Le message du chat propose **[Passer le tour]** et **[Exclure de la partie]** (cliquables).
- Un serveur qui redémarre reprend l'étape en cours là où elle était.

## Commandes

| Commande | Effet | Qui |
|---|---|---|
| `/steveparty skip_turn [pion] [position du contrôleur]` | passe le tour en cours **s'il attend un pion absent** | participant (suit la partie ou possède un pion) à 100 blocs du contrôleur ; opérateur partout |
| `/steveparty exclude <pion> [position du contrôleur]` | retire le pion et tous ses tours suivants ; si c'était son tour, la partie continue | participant à 100 blocs : pour son propre pion, ou pour le pion absent dont c'est le tour ; baguette [Maître du jeu](Pions) en main à 100 blocs : n'importe quel pion ; opérateur : partout |
| `/steveparty leave` (ou `/leave`) | quitte la partie que tu suis ou joues (voir [Quitter la partie](#les-étapes)), où qu'elle soit ; sans partie, efface son interface | tout joueur |
| `/steveparty kick <joueurs>` | fait quitter la partie à ces joueurs (connectés ou non), comme `leave` | opérateur ; baguette [Maître du jeu](Pions) en main : les joueurs d'une partie à 100 blocs |
| `/move_token <nom> <1-10>` | fait avancer de N pas la créature portant ce nom, à 5 blocs ou moins (l'autocomplétion propose les créatures nommées proches) | opérateur |
| `/steveparty minigamepage list` | liste les pages de mini-jeu qui ont une image, avec qui l'a envoyée | opérateur |
| `/steveparty minigamepage clearimage <uuid>` | retire l'image d'une page | opérateur |
| `/partyhud` | ouvre l'écran de disposition de l'[interface de Party](#interface-de-partie) (comme la touche **M**) | tout joueur (commande client) |

- `<pion>` = UUID du pion (proposé par l'autocomplétion). Sans position : la partie en cours la plus proche à 100 blocs.
