# Éphéméride

Une nuit d'étoiles filantes : des vagues d'étoiles rasent le ciel, et un groupe de [[Mulas|Mula]] tombe là où elles sont allées.

<img src="media/mula-ephemeride.gif" width="440" alt="Étoiles filantes qui rasent le ciel nocturne">

▶ [Vidéo complète](media/mula-ephemeride.mp4) · [L'arrivée des Mulas](media/mula-ephemeride-arrivee.mp4)

## Quand ?

- Tirée **une fois par nuit** et par dimension avec ciel (Overworld), au crépuscule (heure 13000).
- Chance = 25 % × (remplissage de la lune)².

| Phase de lune | Chance |
|---|---|
| Pleine lune | **25 %** |
| Gibbeuse (croissante ou décroissante) | 14 % |
| Premier / dernier quartier | 6,25 % |
| Croissant | 1,6 % |
| Nouvelle lune | 0 % |

- **Garantie** à la pleine lune si un joueur se trouve à moins de **16 blocs** (±8 en hauteur) d'une [[Forge à dés|Forge-a-des]] **au niveau maximum** : noyau inséré et soulevé au maximum (256 [[fragments d'étoile|Etoiles]], soit 4 piles, ou des fragments noirs).

## Déroulement

- **6 vagues**, une toutes les **45 s** (la première 3 s après le début). Elle s'arrête au lever du jour.
- À chaque vague, au-dessus de chaque joueur (4 joueurs max) : **5 étoiles filantes** de couleurs au hasard traversent le ciel en ligne droite, basses (5 à 10 blocs au-dessus du sol), toutes dans la même direction.
- Après la **première** vague d'un joueur, un point de chute est enregistré **150 à 600 blocs** plus loin dans la direction des étoiles.

## Les Mulas arrivent

- Au point de chute : un groupe de **3 à 5 Mulas**, presque toutes de la même couleur (bleu, rouge, vert, jaune ou violet). 1 chance sur 3 qu'une d'elles soit d'une autre couleur, et parmi celles-là 1 sur 40 qu'elle soit **noire**.
- Elles apparaissent dès que le chunk est chargé (en y allant), 3 blocs au-dessus du sol. Rien n'est généré à l'avance.
- 1 groupe max par joueur et par éphéméride ; **16 points** en attente max dans le monde.
- Les points de chute restent enregistrés avec le monde, même après l'arrivée des Mulas.

**Astuces**
- Notez la direction des étoiles de la première vague : c'est là qu'il faut marcher, entre 150 et 600 blocs.
- Une forge au niveau max garantit l'événement chaque pleine lune (1 nuit sur 8).

## Commandes (op, niveau 2)

| Commande | Effet |
|---|---|
| `/mula ephemeride start` | Lance une éphéméride tout de suite ; à lancer de nuit (elle s'arrête au jour) |
| `/mula ephemeride nearest` | Coordonnées X Z du point de chute le plus proche, « (waiting) » ou « (they came) » |
