# Déroulement d'une partie

Un Party Controller lance la partie, enchaîne les tours et les mini-jeux ; un Contrôleur de pas fait avancer ou rejouer une partie à la redstone.

<img src="media/partie-poste-de-commande.jpg" width="660">

**En bref** : [[pions|Pions]] liés aux [[cases de départ|Plateau-et-cases]] → « Lancer la partie » (ou levier) sur le Party Controller → chacun lance un dé pour l'ordre → les manches réglées (un tour par pion + un mini-jeu) → fin.

## Party Controller

<img src="media/partie-controleur-de-fete.jpg" width="320">

- **Obtenir** :

  | | | |
  |---|---|---|
  | carte | verre | torche de redstone |
  | lingot d'or | coffre | lingot d'or |
  | lingot de fer | lingot de fer | lingot de fer |
- **Utiliser** :
  - **Clic droit** : ouvre son tableau de bord à cinq onglets, qui tient en entier même avec une grande échelle d'interface. Chaque page a un « i » jaune en haut à droite : le survoler explique à quoi elle sert ; survoler un emplacement ou un bouton dit ce qu'il fait. Un « ! » sur un onglet signale ce qui manque (plateau, pions, catalogue) ; survoler l'onglet dit quoi.
    - **État** : liste ce qu'il faut pour lancer une partie (cliquer une ligne mène à l'onglet qui la règle ; « Lancer la partie » ne s'active que lorsque tout est prêt), puis la suit : le tour, l'étape, ce qui se passe et le joueur en tête, avec une **frise des étapes** : l'étape en cours en doré, les suivantes dans l'ordre (la tête du joueur dont ce sera le tour, les mini-jeux, les évènements), avec le numéro de chaque tour ; la molette la fait défiler. À la fin, le podium et « Nouvelle partie ».
    - **Joueurs** : les pions dans l'ordre de jeu, leur joueur, leurs étoiles, leurs pièces et le classement.
    - **Programme** : l'emplacement du Catalogue de mini-jeux (ses mini-jeux sont listés dans son infobulle) et les **24 emplacements** de [cartes de partie](#boucle-de-partie-pilotée-par-redstone). Sans carte, la partie par défaut s'affiche en cartes translucides (Tour de jeu, Mini-jeu, Répéter autant de fois que de tours) ; poser une carte écrit votre propre programme. Avant de lancer, l'onglet montre la même frise pour le programme posé, boucles Répéter et Début de séquence déroulées.
    - **Gains** : ce que la partie paie après chaque mini-jeu, selon la place : Pièces et Étoiles pour la 1re à la 4e place et pour les participants, de **0 à 99** chacun (défaut : 10 / 5 / 3 / 1 Pièces, 0 pour les participants, 0 Étoile). À partir de la 5e place, on est participant. En équipe, chaque membre reçoit le gain de la place de son équipe ; les ex æquo reçoivent le même gain. Au-dessus de chaque colonne, l'objet qui sert de **Pièce** (l'objet [Pièce](Objets-divers#pièce) par défaut) ou d'**Étoile** (la [Party Star](Etoiles#party-star) par défaut) : clic avec un objet pour le changer (rien n'est pris), à main vide pour revenir à celui par défaut. Pendant la partie, les messages, l'infobulle des cases, l'interface, les infobulles et les menus des cartouches (« Prix (Pépite d'or) ») nomment ces objets par leur nom (dans la langue de chaque joueur, ou leur nom personnalisé s'ils sont renommés) et écrivent les quantités « 5 × Pépite d'or ».
      - **Banque** : le Party Controller a **son propre inventaire** de 27 cases, comme un coffre : le bouton **Banque** de l'onglet Gains l'ouvre (pour qui peut modifier le contrôleur). Les entonnoirs le remplissent et le vident ; cassé, le contrôleur lâche son contenu. Le Party Controller ne crée aucune Pièce ni Étoile : tout ce que la partie paie vient de sa banque, et tout ce qu'elle prend y retourne.
      - **Coffres liés** (en option, pour la capacité ou l'automatisation) : une [Cartouche d'inventaire](Plateau-et-cases#cartouche-dinventaire) dans la case à côté du bouton Banque y ajoute ses coffres (clic droit sur un coffre, une main ou l'autre, ou le Pinceau lieur ; de nouveau pour l'oublier).
      - **Ordre** : la partie prend d'abord dans l'inventaire du contrôleur, puis dans les coffres liés dans leur ordre ; ce qu'elle reçoit (prix d'une étoile, objets pris aux joueurs) va au premier endroit qui a de la place, dans le même ordre. Tout passe par là : gains des mini-jeux, achat d'étoile, cases sans coffre ([Inventaire](Plateau-et-cases#cartouche-dinventaire), [Trichaudron](Plateau-et-cases#case-trichaudron)).
      - Après chaque mini-jeu, le contrôleur y prend les Pièces et Étoiles de la partie (exactement les mêmes objets), en payant la 1re place d'abord, puis les suivantes, les participants en dernier. Si la banque ne suffit pas, un joueur reçoit ce qui reste et les suivants rien, et le chat le signale. Un coffre lié absent ou dans un chunk non chargé est sauté.
      - L'onglet Gains et la ligne « Banque » de l'onglet État indiquent ce que contient la banque et si elle suffit pour un mini-jeu complet. La partie peut toujours être lancée banque vide.
      - **Rien ne naît de rien** : toute Pièce (ou Étoile) reçue pendant une partie sort de la banque, d'un autre joueur ou d'un pot ; toute Pièce prise va quelque part. La banque paie les gains des mini-jeux, les étoiles achetées, les [faces Pièces](Des#faces-spéciales) (et le supplément de *Double pièces*), la base des [Pots communs](Plateau-et-cases#pot-commun), le stock des Boutiques, des Trichaudrons et des cases Inventaire sans coffre. Elle reçoit le prix des étoiles, les paiements des Boutiques, les [faces Dette](Des#faces-spéciales) et les amendes du [Mistigri](Mistigri). Une banque vide ne donne rien (« la banque est vide »). Hors partie, il n'y a pas de banque : ces effets ne donnent ni ne prennent rien.
      - **Objets utilisés** : ce que la partie consomme y retourne : un power-up utilisé, un [dé à module Power-up](Des#modules-de-dé) lancé, une [Clé de portail](Plateau-et-cases#portail-à-clé) utilisée. Stockage plein : l'objet tombe sur le Contrôleur de Party et son joueur le lit en rouge dans le chat. Stockage infini : il l'absorbe, sans message.
      - **Banque infinie** : le bouton **∞** à côté du bouton Banque (onglet Gains) la rend inépuisable : tout ce que la partie lui demande est fourni à volonté, et ce qu'on y dépose disparaît ; son inventaire et ses coffres liés ne servent plus. Seul un joueur en **créatif** ou **opérateur** peut l'activer ou la désactiver (le bouton est grisé pour les autres, et le serveur vérifie). Un Party Controller **posé en créatif** démarre en banque infinie (posé en survie : non), toujours modifiable. Un **∞ doré** flotte alors au-dessus du Party Controller ; le même ∞ précède la ligne « Stockage : infini » du tableau de bord et la ligne « Stockage infini » du panneau des cases qui s'en servent. Les coffres liés à la cartouche d'une case gardent la priorité. Toutes les cases de son plateau sans coffre lié (objet, boutique et son marchand, Trichaudron…) s'en servent pendant la partie ; leur panneau et le stock de la boutique l'indiquent dès la construction. L'onglet Gains, la ligne « Banque » de l'onglet État et le panneau des cases indiquent « Banque infinie ».
    - **Réglages** : le nombre de tours (**1 à 50**), puis deux interrupteurs sur une ligne : la « Manche d'essai » et la « **Partie rapide** ». Partie rapide : les [dés](Des) s'arrêtent seuls 5 s après être au-dessus du pion, et les mini-jeux démarrent sans temps de lecture (description d'un bloc dans le chat), avec un décompte de **3 s**.
    - Les étoiles et pièces d'un joueur sont ces objets dans son inventaire ; classement aux étoiles puis aux pièces, les égalités partagent le rang pendant la partie ; à la fin, le meilleur dé de départ départage (un seul gagnant). Les [[boutiques|Boutiques]] peuvent vendre contre la Pièce.
    - Seul un joueur qui peut construire à cet endroit modifie les réglages ; pendant une partie, seuls un opérateur ou un [Maître du jeu](Pions). Arrêter la partie : ceux-là et celui qui l'a lancée depuis le tableau de bord (lancée à la redstone : n'importe quel joueur de la partie) ; pour les autres, le bouton est grisé et son infobulle dit qui peut. Tout le monde peut « Suivre » la partie pour afficher son [interface](#interface-de-partie).
  - Clic droit avec un Catalogue de mini-jeux : l'insère (l'ancien vous revient).
  - Accroupi + clic droit main vide : reprend le catalogue (refusé tant que le contrôleur est alimenté).
- **Redstone** : un front montant **démarre** la partie aussi (si aucune n'est en cours). Un comparateur lit la **phase** : 0 repos, 1 préparation, 2 tour, 3 mini-jeu, 4 attente d'une cloche, 5 fin.
- **Astuces** : touche **M** (« Configurer l'interface de partie ») pour disposer l'interface. Le contrôleur ne voit que les cases de départ à 100 blocs ou moins, dans les chunks chargés.
- Tant que sa partie est sur une étape de mini-jeu, le Party Controller garde son propre chunk chargé : le mini-jeu peut se terminer, payer les gains et ramener les joueurs même si tout le monde est loin ou dans une autre dimension. L'endroit du mini-jeu, lui, n'est pas gardé chargé.

## Contrôleur de pas (Step Controller)

- **Obtenir** :

  | | | |
  |---|---|---|
  | teinture bleue | sable | teinture rouge |
  | lingot d'or | fiole | lingot d'or |
  | lingot de fer | redstone | lingot de fer |
- **Utiliser** : clic droit = change de mode. Une impulsion n'interrompt jamais rien : si elle ne peut rien faire maintenant, son d'échec.

  | Moment de la partie | Haut : suivant | Côté : rejouer |
  |---|---|---|
  | Lancers d'ordre de jeu | clos : qui n'a pas lancé joue en dernier | tout le monde relance |
  | Tour pas encore lancé (ou pion absent) | tour passé | le joueur rejoue juste après ce tour (une fois) |
  | Tour lancé (pion en route, choix en cours) | rien : le tour finit seul | le joueur rejoue juste après ce tour (une fois) |
  | Cloche de fête qui retient la partie | relâchée | rien |
  | Manche d'entraînement | la vraie manche commence | l'entraînement recommence |
  | Mini-jeu en cours | terminé avec les places des [podiums](#podiums), gains payés | la manche recommence (podiums vidés, sortie des tuyaux) |
  | Tirage, compte à rebours, résultats du mini-jeu ; fin de partie | rien | rien |
- **Ce qu'il pilote** :
  - **Lié au Pinceau lieur de tuiles** à n'importe quel élément d'une partie : une case ou tout bloc du plateau qui tient une cartouche (la partie de ce plateau), le Party Controller, un Contrôleur de mini-jeu, un podium, un socle de mât ou un tuyau d'une page (le mini-jeu de cette page, joué par une partie ou en test), même très loin ou dans une autre dimension. Pinceau tenu : glisser du Contrôleur de pas à l'élément, ou d'une case / du Party Controller au Contrôleur de pas ; repasser efface le lien, annuler/rétablir du pinceau compris. Un seul élément à la fois. Pinceau en main, le lien se voit en pointillés jaunes.
  - Sinon, **lié à une page** : Page de mini-jeu en main, un clic sur le Contrôleur de pas le lie à cette page (un second clic le délie) ; il apparaît dans l'onglet « Résultats » de la page, et son étiquette « Lié : … » s'affiche quand on le regarde avec la Clé ou une page en main. Il pilote le mini-jeu de cette page.
  - Sinon, la partie en cours la plus proche à moins de **64 blocs**.
- **Comparateur** : lit la phase de la partie pilotée, comme sur le Party Controller (0 aucune, 1 préparation, 2 tour, 3 mini-jeu, 4 cloche, 5 fin).

## Catalogue et pages de mini-jeux

<img src="media/partie-catalogue-et-page.png" width="240">

**Catalogue de mini-jeux**
- **Obtenir** (sans forme) : livre et plume + carte + horloge + disque « otherside ».
- **Utiliser** : clic droit dans le vide → 91 emplacements, **pages de mini-jeu uniquement**. Puis l'insérer dans le Party Controller.

**Page de mini-jeu**
- **Obtenir** : 4 pages.

  | | | |
  |---|---|---|
  | | papier | |
  | papier | [Cartouche](Plateau-et-cases#cartouches) | papier |
  | | papier | |
- **Tuyaux d'un mini-jeu** : page en main, clic sur l'embouchure d'un [[tuyau|Tuyaux]] pour le lier ou le délier : même son et même message que pour une cartouche, et les tuyaux liés brillent tant que la page est en main. Page (ou Clé) en main, s'accroupir devant un tuyau ne fait pas entrer dedans. Un tuyau, un podium, un socle de mât ou un Contrôleur de pas cassé (ou remplacé) est oublié par la page dès qu'on la tient en main. La couleur du tuyau donne son rôle :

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
- **Onglet « Tuyaux »** de l'éditeur : chaque tuyau lié est une carte dans la colonne de son rôle, avec une marque à la couleur du tuyau (une fenêtre pour un tuyau à hublot, moitié damier pour le verre). Glisser une carte vers une autre colonne change son rôle ; clic droit la délie ; clic pour repérer le tuyau : il clignote dans le monde pendant **5 s**. Le petit bouton carré de chaque colonne choisit comment ses tuyaux sont utilisés : « L'un après l'autre » ou « Au hasard ».
- **Formats** (onglet « Formats » de l'éditeur) : une page liste ses formats.
  - **Équipes** : 2 à 4 camps ordonnés, chacun « de N à M » joueurs ou plus, tailles égales en option ; **Chacun pour soi** ; **Tous ensemble**.
  - Le nom et le pictogramme se composent tout seuls (« Duel », « 2 contre 2 », « 1 contre tous », « Équipes égales »…).
  - « + » (« Ajouter un format ») ouvre une galerie de formats tout faits, ou un « Format vide » ; chaque puce est un format : clic pour le modifier (genre, joueurs « de … à … », « même taille », « + équipe »), × pour le retirer. Une puce signale le tuyau qui lui manque.
  - Le camp 1 sort par les tuyaux bleus (A), le 2 par les rouges (B), puis violets (C) et orange (D).
  - En partie, seule une page dont un format convient aux équipes du plateau peut être tirée ; le plus précis est joué, en gardant l'ordre du plateau si possible. Pendant la manche, le nom de chaque joueur prend la couleur de son camp.
- **Zone du mini-jeu** : la zone appartient à la page. Dans l'éditeur, « Tracer la zone » ferme l'éditeur et met la page en main en mode tracé :
  - clic droit sur un bloc puis sur un autre pour les deux coins (**128 blocs** par côté au plus) ;
  - accroupi + molette en regardant une face pour la déplacer (Ctrl : ×4) ;
  - accroupi + clic droit dans le vide ou Échap pour finir.
  - **Options de la page** (désactivées par défaut) : « **Restaurer** » (une page avec une zone : remettre l'arène en état, voir [Zone de mini-jeu](#zone-de-mini-jeu)) et « **Aventure** » (les joueurs ne peuvent ni casser ni poser de blocs pendant la manche ; leur mode de jeu leur est rendu à la fin). Le Contrôleur de mini-jeu affiche l'option Aventure (« Mode aventure : oui / non »).
  - La taille s'affiche dans l'éditeur (« Zone : … », bouton « Effacer la zone ») et sur le [Contrôleur de mini-jeu](#contrôleur-de-mini-jeu). Toutes les copies liées partagent la zone. Voir [Zone de mini-jeu](#zone-de-mini-jeu).
- **Onglet « Résultats »** de l'éditeur : il liste ce qui termine le mini-jeu et donne les places : les [podiums](#podiums), les compteurs (socles de mât) et les [Contrôleurs de pas](#contrôleur-de-pas-step-controller) ; on les lie en cliquant dessus page en main (re-clic pour délier), et le « i » de l'onglet rappelle comment ; chaque podium et chaque compteur lié est une carte (clic : le repérer, clic droit : délier). Sans podium lié, le mini-jeu ne désigne aucun gagnant : tous les joueurs sont « participants ».
- **Jouer hors partie** : dans l'éditeur, le bouton « Tester » (ou « Jouer » sur le [Contrôleur de mini-jeu](#contrôleur-de-mini-jeu)) lance le mini-jeu tout de suite, sans Party Controller.
  - Jouent tous les joueurs à **10 blocs** ou moins d'un tuyau lié à la page, avec le rôle du tuyau le plus proche : vert = joueur, bleu / rouge / violet / orange = équipes A à D, blanc ou verre = spectateur ; les tuyaux Entrée et Sortie ne recrutent personne. Seuls les joueurs de la partie de celui qui lance sont pris (s'il n'est dans aucune partie, ceux qui n'en suivent aucune). Celui qui lance loin des tuyaux ne fait qu'observer.
  - Chaque joueur pris le lit dans le chat, avec un bouton **[Quitter le mini-jeu]** ; `/steveparty leave` (ou `/leave`) fait de même : il récupère ses affaires et revient là où il était, le mini-jeu continue sans lui (et s'arrête si plus aucun joueur ne reste).
  - Le mini-jeu se joue dans le format qui convient au plus de joueurs.
  - Tout se passe comme dans une partie : podiums vidés, compteurs à 0, carte du mini-jeu, sortie par les tuyaux, podiums réservés aux joueurs, fin quand toutes les places sont prises, quand tout le monde est placé ou par un Contrôleur de pas lié.
  - La carte de résultats indique ce que vaudrait chaque place, avec « Hors partie : gains non versés » : rien n'est payé, puis chacun revient où il était.
  - Le même bouton devient « Arrêter » : il ramène tout le monde aussitôt, sans carte de résultats.
  - Le bouton est grisé, avec la raison en infobulle (« Impossible de jouer : … »), si la page n'a pas ses tuyaux, si personne n'est près d'un tuyau, s'il manque des joueurs ou si une partie joue déjà ce mini-jeu.
- **Hors partie** : on entre dans le mini-jeu par un [Tuyau de mini-jeu](Tuyaux#tuyaux-de-mini-jeu) (en cuivre, en fer ou en or) programmé avec la page.
- **Éditeur** : clic droit page en main, dans le vide ou sur n'importe quel bloc sauf ceux que la page lie ou dans lesquels elle se range (tuyau, podium, socle de mât, Contrôleur de pas, Contrôleur de mini-jeu) (onglets en intercalaires sur le bord droit, avec une icône ; leur nom, « Page », « Formats », « Tuyaux » ou « Résultats », s'affiche au survol).

  | Champ | Contenu |
  |---|---|
  | Titre | affiché par la roulette |
  | Description | but, règles, astuces. Elle s'écrit comme dans un traitement de texte : sélectionne du texte puis clique sur G, I ou une couleur de la palette (ou Ctrl+B / Ctrl+I) ; ce que tu tapes ensuite prend le même style, et le compteur indique les caractères affichés, **400** au maximum. |
  | Image | bouton « Choisir une image… » ou fichier PNG / JPEG déposé sur la fenêtre ; réduite à 640 × 360 au plus |
- Le contenu est gardé par le serveur. L'image apparaît dans l'infobulle de la page (inventaire, catalogue, Party Controller) et sur une grande carte à l'écran quand le mini-jeu est tiré, avec le compte à rebours, jusqu'au départ.
- **Copies liées** : bouton « Copier » (contre une feuille de papier), ou page + papier à l'établi → une copie liée (étiquette « [Copie liée] » dans l'infobulle) ; modifier une copie les modifie toutes. « Délier » en fait une page à part, avec le même contenu.
- Il faut pouvoir construire pour écrire sur une page (lecture seule en aventure et en spectateur). Les images sont enregistrées avec le nom de qui les a envoyées.
- **Astuces** : la roulette ne tire que les pages dont un format convient aux équipes du moment et qui ont les tuyaux qu'il faut.

## Contrôleur de mini-jeu

- **Obtenir** : 1 contrôleur.

  | | | |
  |---|---|---|
  | papier | verre | torche de redstone |
  | lingot d'or | tuyau de mini-jeu (n'importe lequel) | lingot d'or |
  | lingot de fer | lingot de fer | lingot de fer |
- **Utiliser** : posé dans l'arène, il reçoit la Page de son mini-jeu : clic avec la page pour l'installer, accroupi + clic à mains vides pour la reprendre. Une page n'a qu'un contrôleur.
- Le bloc se tourne vers le joueur qui le pose et montre la page quand il en contient une (une petite feuille sur sa tête).
- **Lampe** : elle indique où en est son mini-jeu : **rouge** quand personne n'y joue, **orange** pendant la manche d'essai d'une partie, **verte** quand il se joue pour de bon (vraie manche d'une partie, ou jeu hors partie).
- Son écran montre la fiche du mini-jeu, s'il peut être joué maintenant et avec qui,, et la taille de sa zone (tracée depuis la page).
- **Hors partie** : « Jouer » lance le mini-jeu avec les joueurs à 5 blocs ou moins de ses tuyaux, chacun dans le rôle du tuyau le plus proche. Les résultats s'affichent mais aucun gain n'est versé, et tout le monde revient à la fin. « Arrêter » ramène tout le monde immédiatement.
- **Redstone (hors partie)** : une impulsion (le contrôleur passe de non alimenté à alimenté) fait comme « Jouer », la suivante comme « Arrêter ». Garder le signal ou le couper ne fait rien. Sans page, ou si le mini-jeu ne peut pas être joué, rien ne se passe. Pendant qu'une partie joue son mini-jeu, la redstone est ignorée : seul le vote « Prêt » lance la vraie manche.
- **Comparateur** : il lit où en est son mini-jeu.

  | Signal | État |
  |---|---|
  | 0 | Personne n'y joue (ou pas de page) |
  | 1 | Manche d'essai d'une partie |
  | 2 | Vraie manche d'une partie |
  | 3 | Joué hors partie (décompte et manche) |
  | 4 | Hors partie : résultats affichés, avant le retour des joueurs |

### Manche d'essai

- En partie, un mini-jeu dont la page est dans un Contrôleur de mini-jeu commence par une **manche d'essai** : même mini-jeu, mêmes équipes, résultats pour du beurre (« Manche d'essai : gains non versés »). Elle recommence après chaque fin tant que tout le monde n'est pas prêt.
- **Prêt** : chaque joueur se dit prêt quand il veut, de n'importe où, avec la touche **Y** (« Mini-jeu : prêt », modifiable dans les commandes), le bouton **[Y] Prêt** du chat (donné au « Partez ! » de la première manche d'essai), en tapant **Y** dans le chat, ou avec le bouton « Prêt » du contrôleur. En haut de l'écran, « Essai — [Y] Prêt 2/4 » et la liste des joueurs montrent qui est prêt.
- Dès que tous les joueurs connectés sont prêts, l'essai s'arrête, chacun ressort de son tuyau et la **vraie manche** commence : elle seule verse les gains.
- Le réglage « Manche d'essai » du Party Controller (onglet Réglages : Activée / Désactivée) la désactive pour toute la partie.

### Zone de mini-jeu

Quand la page a une zone et l'option **« Restaurer »** cochée, chaque manche du mini-jeu (hors partie, manche d'essai ou vraie manche) se joue **à part dans cette zone**, et l'arène est remise comme avant, sans Contrôleur de mini-jeu, si le serveur l'autorise (`miniGameBubble`).

- La remise en état ne s'active que pour une **manche lancée** (en partie, ou « Jouer » / « Tester » hors partie) : entrer dans une arène hors manche, à pied ou par un tuyau de mini-jeu, ne crée aucune bulle ; on y garde son inventaire et rien n'est remis en état.

- **Inventaire de manche** : au départ, les joueurs envoyés dans l'arène laissent leur inventaire, leur coffre de l'Ender et leur expérience à l'entrée et jouent avec un inventaire de manche, vide.
- **Fin de manche** : dès que les résultats sont lus sur les podiums, ou que la manche est arrêtée, chacun retrouve ce qui lui appartient et l'arène est remise telle qu'elle a été construite : blocs, conteneurs, créatures, objets au sol. Les gains d'une partie sont versés ensuite, dans le vrai inventaire.
- Entre deux manches d'essai et avant la vraie manche, la zone est remise en état ; si cela prend un instant, un message l'indique.
- **Pendant une manche** : rien ne traverse la limite de la zone (objets, créatures, eau, feu, explosions, pistons, entonnoirs ; les portails de la zone ne mènent nulle part), les autres joueurs n'y entrent pas, et les spectateurs ne peuvent rien ramasser, jeter ni utiliser, sauf le Contrôleur (vote « Prêt ») et les podiums.
- **Zone refusée** (trop grande pour le serveur, occupée, trop de conteneurs ou d'entités) : hors partie, le mini-jeu ne démarre pas et le Contrôleur dit pourquoi ; en partie, la manche se joue sans protection et les joueurs en sont prévenus.
- Pendant une manche, ni la page ni ses options ne peuvent être changées.
- Le serveur peut désactiver cette protection (`miniGameBubble` dans `config/steveparty.json`, qui contient aussi les limites).

**Sécurité de la zone.**

- À la fin d'une manche, les joueurs sont déposés juste hors de la zone pendant sa remise en état, puis ramenés à leur place. Une sortie ne ramène jamais dans la zone qu'on quitte.
- Un joueur qui, au moment de la paie, joue ailleurs avec un inventaire de manche n'est pas payé : la banque garde ses gains.
- Pendant une manche, vos effets de potion sont mis en pause et votre point d'apparition est conservé : vous les retrouvez à la sortie, et ni les effets obtenus pendant la manche ni un lit utilisé dans l'arène ne vous suivent.
- Si une manche se termine pendant que vous êtes sur l'écran de mort, vous récupérez inventaire et expérience en réapparaissant, même si vous vous déconnectez entre-temps.
- Rien ne traverse la bordure : ni dégâts, ni explosions, ni flèches, ni potions, ni effets.
- Les objets restés dans une fenêtre ouverte (établi, enclume…) quand on vous rend votre inventaire disparaissent avec la manche.
- Mort hors de la zone, vous ne lâchez aucune expérience de la manche.
- Spectateur ou sorti de la zone, vous pouvez encore utiliser le Contrôleur de mini-jeu et les podiums, mais l'objet en main ne fait rien.
- Les pions et le Party Controller d'une partie en cours dans la zone sont intouchables pendant la manche.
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

## Interface de partie

Pendant une partie, l'interface s'affiche pour les joueurs qui la suivent. Elle a trois éléments : la **bande des tours** (en haut au centre), l'**annonce** (juste dessous, elle suit la bande) et le **tableau des scores** (au milieu à droite).

- **Bande des tours** : l'étape en cours en grand, puis les suivantes : les tours des pions en chevrons, les mini-jeux et évènements en médaillons, le prochain mini-jeu toujours visible, « +N » pour les manches restantes. Sous la bande, une bulle « toi » marque ton prochain tour (« toi dans N » sous « +N » quand ce tour est caché), sauf si tous les pions sont les tiens (en solo) ; à ton tour, un « à toi ! » animé apparaît sous l'étape en cours.
- **Tableau des scores** : classe les pions par étoiles puis pièces, avec les objets Étoile et Pièce de la partie en tête de colonne et le nom de chaque pion. Ta propre ligne a un contour doré. La colonne des rangs n'apparaît que lorsque quelqu'un a des étoiles ou des pièces. Au-delà de 8 pions : les 3 premiers, ta ligne avec tes voisins, et le dernier. Un pion renommé pendant la partie (étiquette) montre aussitôt son nouveau nom.
  - Quand le classement change, les lignes glissent jusqu'à leur nouvelle place, et un nombre qui change fait un petit saut.
- **Annonce** : ce qui se passe, à qui de jouer, compteur ; à ton tour, seulement l'action (« Lance le dé ! »).
- **Disposer** : on place chaque élément où l'on veut avec la touche **M** (« Configurer l'interface de partie ») ou la commande **/partyhud** : chacun s'ancre à l'un des neuf points de l'écran (coins, milieux des bords, centre) et grandit depuis ce point. La touche **H** masque ou affiche toute l'interface.
- Ils s'écartent des barres de boss et des effets, disparaissent avec **F1**, et la disposition est gardée dans `config/steveparty-hud.json`.
- **Quelle partie ?** Pendant une partie, l'écran de disposition (**M**) montre sous son titre où est son Party Controller (`x, y, z · distance`, ou sa dimension s'il est ailleurs) et un bouton **Quitter la partie** (deux clics). Au début de la partie, et à chaque connexion tant qu'elle dure, le chat rappelle « Partie en cours : Party Controller en x, y, z. **[Quitter la partie]** ».
- Une partie qui n'existe plus (finie, ou son Party Controller cassé pendant ton absence) ne laisse pas d'interface : elle s'efface à la connexion.

### Faisceau sur le pion

Un faisceau de lumière, comme celui de l'[étoile](Etoiles) mais plus fin et **à la couleur du pion** (celle donnée par la [Baguette de pions](Pions#baguette-de-pions-tokenizer-wand), sinon celle de son nom, sinon blanc), monte au-dessus d'un pion pour montrer à tous qui on attend. Il suit le pion quand il se déplace, apparaît et s'efface en fondu, et se voit de loin, par-dessus les cases et l'eau.

- **Un choix à faire** : tant que le joueur du pion doit décider, du moment où on lui demande jusqu'à ce qu'il ait choisi : le dé de l'ordre de jeu, le dé de son tour (il peut d'abord utiliser un power-up), une fourche, une boutique ou un arrêt boutique, l'achat de l'étoile, une porte à clé, les têtes du [Trichaudron](Trichaudron), et toute fenêtre de choix (dé Chance ou Choix, relancer ou garder, pion à échanger, cible d'un power-up, victime du [Frousseux](Frousseux)…).
- **Une arrivée** : quand un pion s'arrête sur une case, environ **4 s**.
- Rien hors partie ; tous les faisceaux disparaissent à la fin de la partie.

## Boucle de partie pilotée par redstone

<img src="media/partie-cartes.png" width="460" alt="Cartes de partie : Tour de jeu, Mini-jeu, Événement, Répéter, Début de séquence">

**Cartes de partie** (onglet « Programme » du Party Controller) : le programme d'une partie se lit de gauche à droite.

| Carte | Plot en plastique de la recette | Effet |
|---|---|---|
| Tour de jeu | bleu | chaque pion joue une fois |
| Mini-jeu | vert clair | un mini-jeu du catalogue |
| Événement | orange | un **temps mort** : fait sonner les Cloches « Événement » (canal = taille de la pile) ; clic droit sur l'embouchure de [[tuyaux|Tuyaux]] avec la carte pour les lier (8 au plus, re-clic : délié) : les joueurs en sortent ; clic droit en l'air : son **sablier** (aucun, 30 s, 1 min, 2 min, 5 min). Fin au sablier, par une cloche en attente ou un Contrôleur de pas, puis chacun revient (voir [Case Événement](Plateau-et-cases#case-événement)). Shift sur la carte l'explique |
| Répéter | violet | rejoue, autant de fois qu'il y a de cartes dans sa pile, les cartes placées entre la carte Début de séquence la plus proche à sa gauche et elle-même ; sans Début de séquence, elle reprend depuis la carte Répéter précédente ou le début du programme |
| Début de séquence | rose | la carte Répéter suivante reprend d'ici ; sans Répéter après elle, elle ne change rien |
| Fin | jaune | ne joue aucune étape (la fin vient toujours en dernier) ; clic droit sur l'embouchure d'un [[tuyau|Tuyaux]] avec la carte pour la lier (re-clic : déliée) : à la fin de la partie, les joueurs **sortent de ce tuyau** |

- **Obtenir** (sans forme) : un [plot en plastique](Plastique) de la couleur de la carte + papier + redstone → **4 cartes**.
- On peut enchaîner plusieurs boucles indépendantes, par exemple : Début de séquence, Tour de jeu, Répéter ×3, Début de séquence, Mini-jeu, Répéter ×2.
- Sans carte, la partie enchaîne le nombre de tours réglé, chacun suivi d'un mini-jeu.

### Cloche de partie

- **Obtenir** : 1 cloche.

  | | | |
  |---|---|---|
  | | lingot d'or | |
  | lingot d'or | redstone | lingot d'or |
  | lingot de fer | plaque de pression en pierre | lingot de fer |
- **Utiliser** : clic droit = choisir le moment où elle envoie une impulsion. Son comparateur donne une valeur liée au moment :

  | Moment | Comparateur |
  |---|---|
  | Début de partie | nombre de pions |
  | Début de manche | numéro de manche |
  | Début de tour | rang du pion |
  | Dé lancé | valeur du dé |
  | Fin de tour | rang du pion |
  | Mini-jeu tiré | 1 chacun pour soi, sinon le nombre d'équipes |
  | Fin de mini-jeu | nombre de gagnants |
  | Carte ou case Événement | canal de la carte ou de la cartouche |
  | Fin de partie | nombre de pions |
- **Mode attente** (avec la [Clé](Plateau-et-cases#clé)) : la partie se fige à ce moment jusqu'à ce que la cloche reçoive un signal redstone.
- Elle écoute la partie du Party Controller le plus proche à moins de **64 blocs** : à poser près du plateau, pas dans une arène de mini-jeu lointaine.
- Hors partie, elle réagit aux dés et aux arrivées de pions proches.

### Podiums

Les podiums retiennent **qui a gagné** un mini-jeu : plus la colonne est haute, meilleure est la place. Il en existe quatre : **classique**, **d'or**, **d'argent** et **de bronze** ; ce ne sont que des apparences.

- **Obtenir** :
  - Podium : `GPG` / `QRQ` / `QQQ` (G = lingot d'or, P = plaque de pression lourde, Q = bloc de quartz, R = redstone) → 1.
  - Podium d'or / d'argent / de bronze (sans forme) : un podium + un lingot d'or / de fer / de cuivre.
- **Poser** : un podium se pose comme une dalle ; en poser un second dessus en fait un bloc plein, et on peut en empiler davantage. Les podiums empilés forment **une seule colonne**. Un podium plein, une fois cassé, rend deux dalles.
- **Groupe** : les colonnes qui se touchent côte à côte forment un groupe. Les colonnes liées à la même [Page de mini-jeu](#catalogue-et-pages-de-mini-jeux) (page en main, clic sur le podium) rejoignent le groupe, même de loin (**64 colonnes** au plus).
- **Places** : la colonne la plus haute = 1re place, la hauteur suivante = 2e, etc.
- **Même hauteur** : pendant un mini-jeu lié par une page, les podiums de même hauteur forment **une seule place**. En prendre un prend toute la place : un joueur seul y apparaît sur la colonne qu'il a prise, une équipe s'y répartit à raison d'un membre par colonne (les membres en trop sont nommés sur la dernière). Refaire le geste sur l'une de ses colonnes libère toute la place. Hors mini-jeu, chaque colonne reste indépendante.
- **Prendre un podium** : s'accroupir dessus ou clic droit. Recommencer sur son propre podium = le quitter. Un podium occupé peut être pris. Un podium par joueur (par équipe en jeu par équipes). Une mini-figurine à la peau du joueur, avec une étiquette, s'affiche dessus. Pendant le mini-jeu d'une partie, seuls ses participants peuvent en prendre un.
- **Redstone** : une impulsion dans n'importe quel bloc d'une colonne fait ce que la [Clé](Plateau-et-cases#clé) a réglé (clic droit sur le podium pour changer) :

  | Réglage | Effet de l'impulsion |
  |---|---|
  | (défaut) | inscrit le joueur le plus proche sur ce podium |
  | plus haute place libre | donne au joueur le plus proche (pas encore placé) la plus haute place libre |
  | vider | vide ce podium |
  | réinitialiser | réinitialise tout le groupe |
- Comparateur : **15** tant que le podium est occupé.
- **Compteur** : un [socle de Mât d'arrivée](Mat-d-arrivee) qui touche un podium, ou lié avec la page, est le compteur du groupe ; avec le réglage « But : par joueur » de son mât, chaque joueur qui atteint le but prend la plus haute place libre.
- **Réinitialiser** (ne touche jamais aux monnaies) : automatique à chaque départ de mini-jeu ; accroupi + clic droit avec la Clé ; socle de mât en mode « Signal arrière : remise à zéro » ; `/steveparty podium reset` (groupe le plus proche à 48 blocs, opérateur) ; impulsion sur un podium réglé sur vider / réinitialiser.
- **Bannière** : une colonne de podiums forme un seul bloc visuel : la plaque colorée n'apparaît qu'au sommet, le socle qu'au pied, et la banderole pend depuis le sommet sur un bloc de hauteur dès que la colonne fait au moins un bloc et demi (bloc plein + dalle) ; une dalle seule n'a qu'une étiquette. On la marque avec le [[Marteau à pochoirs|Panneaux-et-pochoirs]], ou avec un pochoir et une teinture (un dans chaque main) ; une éponge mouillée l'efface.

**Exemple « 10 sauts »** : socle de mât avec la source « Un critère de scoreboard » `minecraft.custom:minecraft.jump`, mât réglé « au moins 10 » + « But : par joueur », et un escalier de podiums contre le socle : bloc plein + dalle (1er), bloc plein (2e), dalle (3e).

### Tirelire

La Tirelire est un cochon en céramique aux proportions du cochon de Minecraft, avec une fente à pièces sur le dos ; elle regarde vers le joueur qui la pose. Quand elle paie, elle grogne de contentement, les objets jaillissent de la fente et autour de chaque joueur payé, et ce qu'il a reçu (« +5 », en vert) ou payé (« -20 », en rouge) flotte au-dessus du cochon et de sa tête ; quand elle ne peut rien faire, grognement déçu et petit nuage au groin.

- **Obtenir** : 1 tirelire.

  | | | |
  |---|---|---|
  | | pépite d'or | |
  | terre cuite rose | coffre | terre cuite rose |
  | terre cuite rose | redstone | terre cuite rose |
- **Utiliser** : à chaque impulsion redstone, applique sa [cartouche d'inventaire](Plateau-et-cases#cartouche-dinventaire) : donne les objets des stockages liés, prend au joueur les objets marqués négatifs. Sans stockage lié, elle puise dans la banque de la partie, comme une case.
- **Menu** (clic droit main vide, ou à la clé) : l'emplacement de la cartouche (vide, il montre en transparence la cartouche d'inventaire attendue) et un bouton par cible (le nom au survol) ; à droite, le [menu de la cartouche](Plateau-et-cases#cartouches) insérée, pour régler sur place ce qui est donné ou pris :
  - dé : le **joueur du tour**. Entre deux tours, celui qui vient de jouer : une cloche « fin de tour » branchée à la tirelire paie le joueur dont le tour se termine, une cloche « début de tour » celui qui commence ; pendant un mini-jeu ou un événement, le dernier à avoir joué. Hors partie : le joueur le plus proche ;
  - podium d'or : les **gagnants du dernier mini-jeu** de la partie (personne avant le premier mini-jeu) ;
  - Party Controller : **tous les joueurs de la partie** (hors partie : tous les joueurs à 8 blocs) ;
  - boussole : le **joueur le plus proche** (à 8 blocs, spectateurs exclus).
- **La regarder** : un petit panneau doré au-dessus montre sa cible et ce que donne sa cartouche (« +N » en vert) ou ce qu'elle prend (« -N » en rouge), un « / » entre les objets quand un seul passe à la fois (aléatoire ou à tour de rôle).
- En mode « tous les objets », c'est tout ou rien : de quoi vendre une étoile contre des pièces.
- Comparateur : **15** si la dernière impulsion a réussi.
- Elle agit sur la partie du Party Controller le plus proche à moins de **64 blocs** (le joueur « le plus proche » : à 8 blocs) : à poser près du plateau, pas dans une arène de mini-jeu lointaine.

## Les étapes

<img src="media/partie-lancer-de-des.jpg" width="320">

| # | Étape | Ce qui se passe | Fin de l'étape |
|---|---|---|---|
| 1 | Démarrage | Les pions **posés sur la case de départ à laquelle ils sont liés** entrent en jeu (une case encore liée à un pion parti ou disparu n'ajoute personne) ; leurs propriétaires suivent la partie. Deux pions de couleurs identiques ou trop proches : le second prend une autre couleur, libre. Chat : « Le jeu a commencé ! » | automatique |
| 2 | Lancers de départ | Chaque propriétaire lance un [dé](Des) par pion, un seul lancer chacun. Ordre = lancer le plus haut d'abord (égalité : ordre précédent ; pion sans lancer : dernier). | quand tous les pions dont le propriétaire est connecté ont lancé |
| 3 | Préparation | Crée la suite de la partie : les [cartes](#boucle-de-partie-pilotée-par-redstone) de l'onglet Programme, ou sans carte les **manches** réglées (un tour par pion puis un mini-jeu), et la fin. « La fête peut commencer. » | 1 s après |
| 4 | Tour d'un pion | Seul ce pion peut bouger. Son propriétaire lance un dé, un seul ([un seul lancer](Des#lancer)), le pion avance (voir [Plateau et cases](Plateau-et-cases)). | quand le pion **finit** ses pas sur une case (le rôle de la case s'applique d'abord) |
| 5 | Mini-jeu | Tirage des équipes et du mini-jeu (voir ci-dessous), puis départ des joueurs par les tuyaux. | [Podiums](#podiums) ou Contrôleur de pas (voir « Fin du mini-jeu et gains ») |
| 6 | Fin | « La partie est terminée ! » Une carte « Fin de la partie » en haut de l'écran (12 s) et le chat donnent le classement : une place par joueur, avec ses pièces et ses étoiles ; les étoiles d'abord, puis les pièces, puis le meilleur dé de départ. Les pions sont libérés. | un nouveau front redstone relance une partie |

### Fin de la partie

- **Podiums** reliés au Party Controller avec le [[Pinceau|Plateau-et-cases#relier-les-cases]] : les meilleurs pions y montent, un par colonne, le 1er sur la plus haute, tournés vers l'avant. Au-dessus, un **panneau doré « Fin de la partie »** donne le classement (place, nom, étoiles, pièces), jusqu'au lancement de la partie suivante ; il se voit jusqu'à 64 blocs.
- **Cases Arrivée** reliées au Party Controller : les pions suivants s'y rassemblent (à plusieurs sur une case : en petit, ils tournent lentement).
- Les autres pions **retournent sur leur case de départ** (ci-dessous). Un pion rassemblé sur un podium ou une case Arrivée **joue quand même la partie suivante** depuis sa case de départ, où il est replacé, à sa taille ; repris à la main (à plus de 2,5 blocs), il n'est plus rassemblé.
- **Carte Fin** dans le programme, liée à un tuyau : les joueurs sortent de ce tuyau.
- Chaque partie retient ce que fait chaque joueur (pièces et étoiles au fil des tours, cases où il s'arrête, dés, objets utilisés, mini-jeux gagnés et perdus, cases parcourues), pour un futur bilan de fin de partie ; rien ne l'affiche encore.

**Retour des pions** : à la fin de la partie, chaque pion est libéré et retourne sur **sa** case de départ (celle d'où il est parti), immobile, avec un petit nuage de fumée là où il part et là où il arrive. Il descend de ce qu'il chevauchait (tuyau…) et ce qui le chevauche vient avec lui ; son déplacement en cours est oublié. Un pion dont la case de départ a disparu (cassée ou devenue une autre case) reste où il est. Un pion ou une case de départ dans un chunk non chargé : le pion y retourne dès que les deux sont chargés.

**Arrêter la partie** : le bouton « Arrêter la partie » de l'onglet État (deux clics), la commande `/steveparty party stop <x y z>` ou un Party Controller cassé terminent la partie aussitôt, sans gagnant : l'étape en cours s'arrête (un mini-jeu ramène ses joueurs sans gains), les spectacles des cases en cours (Glandouille, Frousseux, Mistigri) s'interrompent et les pions retournent sur leurs cases de départ comme ci-dessus.

**Quitter la partie** : `/steveparty leave`, le **[Quitter la partie]** du chat ou le bouton de l'écran **M**, de n'importe où, même si le Party Controller est loin ou dans un chunk non chargé. Tu ne suis plus la partie (son interface disparaît) et chacun de tes pions (ceux dont tu es le propriétaire ou que tes tours nomment) en sort comme à la fin : ses dés rendus, son magasin et son choix d'étoile annulés, ses tours suivants retirés, libéré et renvoyé sur sa case de départ. Si c'était ton tour, le joueur suivant joue aussitôt ; pendant les lancers de l'ordre de jeu, la partie part sans toi dès que les autres ont lancé ; pendant un mini-jeu, tu récupères ce que tu possèdes et reviens là où tu étais (de même pour un mini-jeu joué hors partie). Tu **gardes** tes Pièces, Étoiles et bonus : rien n'est pris ni donné. Tout le monde est prévenu (« X a quitté la partie »). Si le dernier joueur part, la partie se termine comme si elle était arrêtée.

Un joueur dont un pion est dans la partie mais qui était absent à son lancement la suit dès qu'il se connecte.

**Équipes du mini-jeu** (d'après la case où se trouve chaque pion)
- **Équipe A** : les joueurs dont le pion est sur une case positive ; **Équipe B** : ceux sur une case négative, quel que soit leur nombre (1 contre 3 compris). Les joueurs sur une case neutre vont dans l'une ou l'autre.
- À trois ou quatre joueurs, un mini-jeu à 3 ou 4 équipes se joue à un joueur par équipe.
- Seules les pages dont un format convient à ces équipes (et dont les tuyaux les accueillent) sont gardées ; le format le plus précis est joué, en gardant l'ordre du plateau si possible.
- Roulette de 12 à 19 titres de pages dans la barre d'action, puis le mini-jeu choisi en titre, avec la carte de sa page (image, compte à rebours).
- Pas de catalogue, catalogue vide ou aucune page compatible : l'étape est passée.
- Une [case Mini-jeu](Plateau-et-cases#case-mini-jeu) lance aussi un mini-jeu, juste après le tour du pion qui s'y arrête : ses équipes suivent son mode (VS : ce joueur contre les autres ; chacun pour soi ; ou au choix de ce joueur).
- **Départ** : après la roulette et le compte à rebours de **3 s**, tous les joueurs sortent en même temps d'un tuyau de leur rôle (plusieurs joueurs par tuyau compris) ; s'il y en a plusieurs, ils sont répartis dans l'ordre des tours et dans l'ordre où les tuyaux ont été liés. Le public sort par les tuyaux Spectateurs. En sortant, chacun regarde dans le sens du tuyau : celui de l'embouchure si elle est sur le côté, celui du tuyau avant qu'il ne monte pour une embouchure vers le haut.
- **Début du mini-jeu** : les joueurs restent figés (ni marcher, ni sauter, ni frapper, ni utiliser) :
  - le chat des joueurs et du public reçoit « Mini-jeu : … », puis la description **phrase par phrase**, chacune laissée le temps d'être lue (2 à 8 s selon sa longueur) ;
  - **Prêt** : chaque joueur peut dire qu'il a compris, avec la touche **Y**, le bouton **[Y] Prêt** du chat ou en tapant **Y** dans le chat (ce « Y » n'est pas envoyé aux autres). En haut de l'écran, « [Y] Prêt 1/3 ». Dès que tous sont prêts, le reste de la description s'affiche d'un coup ;
  - puis un décompte discret de **5 s** (les chiffres en sous-titre, l'arène reste visible) et « Partez ! ».
  - Une manche qui recommence (manche d'essai, vraie manche après l'essai, manche rejouée) n'a que le décompte. En [partie rapide](#party-controller) : description d'un bloc, sans vote, décompte de **3 s**.
- **Encart du mini-jeu** : tant qu'un joueur est dans une manche (en partie ou hors partie), l'interface de partie (frise, classement) laisse place, en haut de l'écran, à un encart : le nom du mini-jeu, son objectif (la première phrase de sa description), son équipe (sa couleur ; « Spectateur » pour le public) et le type (« Chacun pour soi », « Tous ensemble », « 2 contre 2 »…).
- **Fin du mini-jeu et gains** : le mini-jeu se termine quand toutes les places sont prises, quand tous les joueurs (ou équipes) en ont une, ou par un [Contrôleur de pas](#contrôleur-de-pas-step-controller). Les joueurs sans place sont « participants ». Une carte « Résultats » s'affiche pour les joueurs du mini-jeu et ceux de la partie (pas pour les autres joueurs proches), et les [gains](#party-controller) sont payés.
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
| `/move_token <nom> <1-10>` | fait avancer de N pas le mob portant ce nom, à 5 blocs ou moins (l'autocomplétion propose les mobs nommés proches) | opérateur |
| `/steveparty minigamepage list` | liste les pages de mini-jeu qui ont une image, avec qui l'a envoyée | opérateur |
| `/steveparty minigamepage clearimage <uuid>` | retire l'image d'une page | opérateur |
| `/partyhud` | ouvre l'écran de disposition de l'[interface de partie](#interface-de-partie) (comme la touche **M**) | tout joueur (commande client) |

- `<pion>` = UUID du pion (proposé par l'autocomplétion). Sans position : la partie en cours la plus proche à 100 blocs.
