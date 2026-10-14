# Mula et Forge à dés

Une [[Forge à dés|Forge-a-des]] avec son noyau de gravité devient la maison des [[Mulas|Mula]] proches : elles restent autour et dansent autour du noyau.

<img src="media/mula-forge-danse.gif" width="440" alt="Six Mulas dansant l'Infini autour du noyau d'une Forge à dés">

▶ [Vidéo de présentation des Mulas](media/mula-showreel.mp4)

## S'installer à une forge

- **Obtenir** : une Forge à dés **activée** ([[noyau de gravité|Etoiles]] inséré).
- **Utiliser** : toute Mula à moins de **16 blocs** (à l'horizontale) de la forge y élit domicile. Vérifié une fois par seconde.
- **64 Mulas au plus** par forge : celles déjà installées d'abord, puis les plus proches. Les autres restent libres.
- Exceptions : une Mula en laisse, une Mula que son propriétaire emmène, une Mula déjà installée à une autre forge active.
- Elle reste ensuite dans la zone : **16 blocs** autour, de **4 blocs sous** à **24 blocs au-dessus** de la forge. La nuit, elle scintille au-dessus de la forge.
- **Quitter la maison** : forge cassée ou noyau retiré, ou Mula emmenée (apprivoisée qui suit son propriétaire, ou en laisse) à plus de **32 blocs**.
- Une Mula apprivoisée dont le propriétaire est à moins de 14 blocs de la forge reste danser au lieu de le suivre.

<img src="media/mula-forge-etapes.jpg" width="100%" alt="Forge sans noyau, noyau levé, Mulas qui dansent">

*Forge sans noyau (les Mulas errent) → noyau levé → elles viennent danser.*

**Astuces**
- Éclater à la maison : une Mula pleine qui éclate près de sa forge fait une petite boucle haute de 10-16 blocs et retombe à **2-4 blocs de la forge**, au lieu de partir à 100-400 blocs.

<img src="media/mula-forge-eclatement.gif" width="440" alt="Une Mula éclate près de la forge et retombe à côté">

## Les danses

- Dansent : les Mulas de la maison à moins de **11 blocs** de la forge, ni assises ni effrayées.
- Autour d'une Forge à dés, les Mulas dansent ensemble : chaque figure s'élargit avec le nombre de Mulas (jusqu'à **12** sur une même figure), puis les suivantes forment un deuxième et un troisième anneau qui tournent en sens inverse. Au-delà de **32** Mulas, elles dansent à tour de rôle à chaque nouvelle danse, et les autres regardent le spectacle depuis le bord, tournées vers la forge, en applaudissant sur le rythme.
- Une danse dure **26 s** (520 ticks), puis la forge passe à la suivante (transition de 3 s). Deux forges voisines ne dansent pas en même temps (ordre décalé selon la position).
- Les danseuses sautent par-dessus le noyau quand la figure passe au centre.

| # | Danse | Figure | Style |
|---|---|---|---|
| 1 | Carrousel d'étoiles (Carousel of Stars) | Ronde synchronisée qui ondule comme un manège | Pirouette |
| 2 | Rosace (Rose Window) | Chacune dessine les pétales d'une rose | Balancement |
| 3 | Infini (Infinity) | Lemniscate qui tourne lentement | Balancement |
| 4 | Dentelle de Lissajous (Lissajous Lace) | Entrelacs 3:2 dans l'air | Pirouette |
| 5 | Escalier étoilé (Starlit Staircase) | Hélice qui monte puis redescend | Mains tendues |
| 6 | Planètes et lunes (Planets and Moons) | Grand cercle lent + petites boucles rapides | Pirouette |
| 7 | Tournesol en fleur (Sunflower Bloom) | Spirale d'angle d'or qui respire | Balancement |
| 8 | Comète tressée (Braided Comet) | Trois brins qui se croisent dessus-dessous | Mains tendues |
| 9 | Valse au clair de lune (Moonlight Waltz) | Couples main dans la main qui tournent en cercle | Mains tendues |
| 10 | Nova battement de cœur (Heartbeat Nova) | L'anneau bat comme un cœur, tout le monde saute ensemble | Pirouette |

## Explosion du noyau : réaction en chaîne

- **Utiliser** : un joueur qui frappe le noyau flottant (main, flèche, projectile) le fait exploser (puissance 2, ne casse aucun bloc, projette tout dans un rayon de 8 blocs). Le noyau est perdu, la forge redevient inactive. Les explosions, le feu et les monstres ne le déclenchent pas.
- Toutes les Mulas de cette forge (64 au plus) éclatent **l'une après l'autre**, de la plus proche du noyau à la plus éloignée (une tous les 4 ticks).
- Elles partent en étoiles filantes **réparties tout autour de la boussole**, à **100-400 blocs** (noires : 500-2000), et renaissent là-bas.
- Elles ne lâchent **aucun fragment** (une explosion n'est pas un repas).

**Astuces**
- Pour « libérer » toutes les Mulas d'une forge d'un coup, frappez le noyau ; pour une seule, emmenez-la en laisse à plus de 32 blocs.
