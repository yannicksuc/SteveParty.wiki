# Développement

Compiler, tester et lancer un serveur + client de dev. JDK 21, tout passe par le wrapper Gradle.

## Gradle

| Commande | Effet |
|---|---|
| `./gradlew build` | compile le mod → `build/libs/steveparty-0.1-SNAPSHOT.jar` |
| `./gradlew runGametest` | tests en jeu (Fabric GameTest) sur un serveur dédié : **261 tests** dans 24 classes (`src/gametest`), rapport `build/gametest/junit.xml` |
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

- Réglages dans `gradle/dev-server.gradle` : dossier `run-server/`, port **25580** (RCON 25590), mode hors ligne, créatif, paisible, jour éternel, beau temps, `LordFinn` op. Port par checkout : `-PdevServerPort=25581` ou `devServerPort=` dans `gradle.properties`.
- Logs et état dans `.dev-launch/`.

## Plateau de démo

```
python scripts/demo-board/build_demo_board.py
.\scripts\dev.ps1 cmd "reload"
.\scripts\dev.ps1 cmd "function steveparty_demo:board"
```

Construit une boucle de 20 cases (2 départs, 2 cases bleues et 2 rouges reliées à un coffre d'émeraudes), un contrôleur de fête, un contrôleur de pas avec leviers, 2 pions et un kit (dés, baguette, pion, clé, cartouches) pour `LordFinn`.
