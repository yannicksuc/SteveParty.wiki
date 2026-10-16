<p align="center"><img src="media/home-hero.jpg" alt="Steve Party Maker" width="100%"></p>

# Steve Party Maker

Un jeu de plateau façon « party game » dans Minecraft : construisez un plateau, lancez les dés, déplacez vos pions, gagnez des étoiles.
Tout se construit en survie, bloc par bloc, et se pilote à la redstone.

## Installation

| | Version |
|---|---|
| Minecraft | **1.21.1** (Java 21) |
| [Fabric Loader](https://fabricmc.net/use/) | 0.16.9 ou plus |
| [Fabric API](https://modrinth.com/mod/fabric-api) | 0.116.17+1.21.1 |
| [GeckoLib](https://modrinth.com/mod/geckolib) | 4.7.3 ou plus (Fabric 1.21.1) |
| Recommandé : [REI](https://modrinth.com/mod/rei) | pour lire les recettes en jeu, et voir chaque tuile et sa cartouche ([[Plateau et cases|Plateau-et-cases]]) |
| Recommandé : [Modonomicon](https://modrinth.com/mod/modonomicon) | le livre guide de Steve Party : un livre + des [granulés de plastique](Plastique) à l'établi (sans forme) |
| Recommandé : [Sodium](https://modrinth.com/mod/sodium) + [Iris](https://modrinth.com/mod/iris) | performances et shaders |

1. Installer Fabric Loader pour Minecraft 1.21.1.
2. Déposer dans `mods/` : Fabric API, GeckoLib et le `.jar` de SteveParty (`./gradlew build` → `build/libs/steveparty-0.1-SNAPSHOT.jar`, voir [[Développement|Developpement]]).
3. Lancer le profil Fabric. Les objets sont rangés dans quatre onglets créatifs : **Steve Party : plateau** (Contrôleur de Party, cartes de Party, cases, cartouches, pions, boutique, Pièces et Étoiles, dés et Forge à dés, power-ups), **Steve Party : mini-jeux** (Contrôleur de mini-jeu, pages, tuyaux, mâts, podiums, gadgets), **Steve Party : créatures** (les œufs d'apparition, chacun suivi de ce qui va avec la créature) et **Steve Party : construction** (pochoirs, panneaux, plastique, blocs polis ; la bibliothèque complète des pochoirs ferme l'onglet).

**Lire une infobulle.** Elles sont courtes et suivent le même ordre : sous le nom, quelques **étiquettes** seulement quand elles apprennent quelque chose (`[Power-up]`, `[Configurable]`, `[Tamponnée]`…) ; ce que cet exemplaire a de particulier (contenu, réglage principal, signataire…) ; une phrase si le nom ne suffit pas. Maintenez **Maj** pour les contrôles qu'on ne devine pas (`[Touche] action`, avec vos touches) et les règles qui surprennent. Les recettes, y compris les spéciales (vider une tuile, tailles de tuile, copie d'un Piège signé), sont dans REI.

## Par où commencer

**Le plateau**

| Page | En bref |
|---|---|
| [Plateau et cases](Plateau-et-cases) | Tuiles (poses, tailles, tampons), points de passage, cartouches, pinceau lieur, Clé à molette et aiguilleur redstone : construire le parcours. |
| [Pions](Pions) | N'importe quelle créature devient un pion avec la baguette de pions ; le ranger et le poser avec un Réceptacle de Pion. |
| [Déroulement d'une partie](Deroulement-d-une-partie) | Contrôleur de Party, Magnéto de Party, manches, mini-jeux : lancer et mener une partie. |
| [Dés](Des) | Dés simple, double et triple : lancer, résultats, recettes. |
| [Forge à dés](Forge-a-des) | Graver ses propres faces de dé et forger des dés sur mesure. |
| [Étoiles](Etoiles) | Fragments d'étoile en 16 couleurs, blocs de fragments et Party Star. |
| [Mât d'arrivée](Mat-d-arrivee) | Le mât à drapeaux de l'arrivée : sauter au sommet, marquer, suivre les scores. |

**Commerce**

| Page | En bref |
|---|---|
| [Boutiques](Boutiques) | Étal, caisse enregistreuse et clé de commerçant : tenir une boutique. |
| [Marchand en carton](Marchand-en-carton) | Le villageois caché dans un carton qui vend les offres de votre boutique, et son bandana. |

**Créatures**

| Page | En bref |
|---|---|
| [Frousseux](Frousseux) | Le fantôme-bougie des grottes : 17 couleurs, vraie lumière, voleur d'objets brillants, lampe de compagnie une fois apprivoisé, bougeoir. |
| [Trichaudron](Trichaudron) | La tortue du Nether à trois têtes et cuve de lave : il pompe la lave, crache de la vapeur brûlante, s'apprivoise comme un cheval quand on l'a vidé, et se monte à trois. |
| [Glandouille](Glandouille) | Le gland grognon des forêts : il charge et bouscule sans blesser, s'empile en tours, se fait écraser (« pouic »). |
| [Mistigri](Mistigri) | Le gros chat noir de la malchance : né d'un chat noir et d'un dé tombé sur 1, il porte malheur à qui croise son chemin, fait tomber les objets, dort sur les coffres ; sa case rend des sentences. |
| [Pie](Pie) | La gardienne de la Cagnotte : elle vit sur son nid près de la case, va chercher les mises et apporte la cagnotte au gagnant. |
| [Pétaroule](Petaroule) | Le wagonnet vivant des mines, chargé de TNT ou de fusées : rails, et patate chaude au briquet. |
| [Mula](Mula) | La petite créature d'étoile volante : nourriture, croissance, étoile filante, renaissance. |
| [Mula et Forge](Mula-et-Forge) | La forge à dés devient la maison des Mulas proches, qui dansent autour. |
| [Éphéméride](Ephemeride) | Une nuit d'étoiles filantes qui fait tomber des Mulas ; le Télescope pour les retrouver. |
| [Marchand en carton](Marchand-en-carton) | Le villageois caché dans un carton (voir Commerce). |

**Décor et objets**

| Page | En bref |
|---|---|
| [Plastique](Plastique) | Blocs façon jouet en 16 couleurs, qui flottent ; plots, barrières, interrupteur. |
| [Tuyaux](Tuyaux) | Tuyaux de voyage en plastique ou en verre : on entre par une embouchure, on ressort par une autre. |
| [Panneaux et pochoirs](Panneaux-et-pochoirs) | Découper un motif dans un pochoir, le peindre ou le graver sur panneaux, murs et sols ; trouver les motifs dans les coffres ; le marteau à pochoirs. |
| [Blocs de construction](Blocs-de-construction) | Terre cuite et béton polis, briques biseautées, carrelages en damier, escaliers, dalles, murets. |
| [Objets divers](Objets-divers) | Looting Box, bloc de villageois, chaussures de triple saut, ventouse, enchantement Maître du jeu… |

**Blocs de partie et explosions** : les blocs qui composent une partie (cases du plateau, contrôleurs, podiums, socles et mâts d'arrivée, tuyaux de mini-jeu, antenne, forge à dés, télescope, étal, caisse…) ne sont pas détruits par les explosions, le Wither ni le dragon, mais se minent normalement.

**Pour les développeurs** : [[Développement|Developpement]] (compiler, tests, serveur de dev).
