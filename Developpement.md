# Développement

Compiler, tester et lancer un serveur + client de dev. JDK 21, tout passe par le wrapper Gradle.

## Gradle

| Commande | Effet |
|---|---|
| `./gradlew build` | compile le mod → `build/libs/steveparty-0.1-SNAPSHOT.jar` |
| `./gradlew runGametest` | tests en jeu (Fabric GameTest) sur un serveur dédié : **~300 tests** dans 29 classes (`src/gametest`), rapport `build/gametest/junit.xml` ; chaque échec aussi dans la console (`FAILED <test>: <raison>`) |
| `./gradlew runDatagen` | régénère `src/main/generated` (recettes, modèles, tables de butin, tags) |
| `./gradlew runClient` | client solo (Sodium, Iris et REI chargés en dev) |
| `./gradlew runServer` / `runClientJoin` | serveur de dev / client qui le rejoint, au premier plan |

## Serveur et client de dev : `scripts\dev.ps1`

| Commande | Effet |
|---|---|
| `.\scripts\dev.ps1 up` | serveur en arrière-plan, puis client (`LordFinn`) dès que le serveur est prêt (par défaut) |
| `.\scripts\dev.ps1 server` / `client` | l'un des deux seulement |
| `.\scripts\dev.ps1 status` | serveur et client : en marche ou non (PID) |
| `.\scripts\dev.ps1 stop [server\|client]` | arrêt propre du serveur par RCON (`save-all flush` + `stop`), du client, ou des deux |
| `.\scripts\dev.ps1 tail server\|client` | suit le log (Ctrl+C arrête le suivi, pas le processus) |
| `.\scripts\dev.ps1 cmd "<commande>"` | lance une commande serveur par RCON et affiche la réponse |
| `-Port 25581` | vise le serveur d'un autre checkout / worktree (RCON = port + 10) |
| `-Foreground` | garde la fenêtre du client devant ; par défaut il s'ouvre en fenêtré, **derrière** les autres fenêtres, sans prendre le focus ni la souris |

- Réglages dans `gradle/dev-server.gradle` : dossier `run-server/`, port **25580** (RCON 25590), mode hors ligne, créatif, paisible, jour éternel, beau temps, `LordFinn` op. Port par checkout : `-PdevServerPort=25581` ou `devServerPort=` dans `gradle.properties`.
- Logs et état dans `.dev-launch/`.
- **Mods de dev** (optionnel) : les jars de `dev-mods/` (ignoré par git) sont chargés en dev seulement ; un `local.gradle` (ignoré par git) ajoute des réglages propres à la machine.

## Plateau de démo

```
python scripts/demo-board/build_demo_board.py
.\scripts\dev.ps1 cmd "reload"
.\scripts\dev.ps1 cmd "function steveparty_demo:board"
```

Construit une boucle de 20 cases (2 départs, 2 cases bleues et 2 rouges liées à un coffre d'émeraudes), un Contrôleur de Party, un contrôleur de pas avec leviers, 2 pions et un kit (dés, baguette, Réceptacle de Pion, Clé à molette, cartouches) pour `LordFinn`.

## Monde de test

```
python scripts/test-world/build_test_world.py
.\scripts\dev.ps1 cmd "forceload add 1936 1952 2095 2079"
.\scripts\dev.ps1 cmd "reload"
.\scripts\dev.ps1 cmd "function steveparty_test:build"
.\scripts\dev.ps1 cmd "function steveparty_test:welcome"
```

Zone à part (x 1936..2095, z 1952..2079, sol y 99) avec chaque fonction du mod : un plateau de 30 cases orientées avec diagonales, une zone de départ à 4 cases de départ (un pion chacune) et un raccourci dangereux (5 émeraudes par case, un piège « Stop » piloté par aiguilleur + levier) ; à l'est, un terrain de 20×20 par thème (dés, boutiques, mât d'arrivée, plastique, panneaux, blocs, divers, coffres de chaque objet, enclos des Mulas autour d'une Forge à dés active). `welcome` (joueur connecté) donne le kit, met le jour et téléporte au plateau.

## Configuration du serveur

Un seul fichier : `config/steveparty.json`.

| Clé à molette | Défaut | Rôle |
|---|---|---|
| `miniGameBubble` | `true` | protège les [zones de mini-jeu](Deroulement-d-une-partie#zone-de-mini-jeu) |
| `miniGameBubbleMaxSize` | 128 | côté maximal d'une zone, en blocs |
| `miniGameBubbleMaxJournal` | 262144 | changements retenus pendant une manche |
| `miniGameBubbleMaxBlockEntities` | 1024 | conteneurs (entités de bloc) au plus dans une zone |
| `miniGameBubbleMaxEntities` | 1024 | entités au plus dans une zone |
| `miniGameBubbleRestorePerTick` | 2048 | blocs remis en état par tick, budget partagé entre toutes les zones en remise en état (chacune une part égale, au moins 16 blocs) |
| `miniGameBubbleForbiddenBlocks` / `Items` / `Entities` | vides | blocs, objets et entités interdits dans les zones (ids, `#tags`, `modid:*`) |
| `mulaMaxSites` | 10 | lieux d'apparition de Mulas par dimension ([Éphéméride](Ephemeride)) |
| `switchableBlocks` | vide | blocs que l'[interrupteur sauteur](Plastique) peut faire disparaître (ids ou `#tags`), relu à `/reload` |
