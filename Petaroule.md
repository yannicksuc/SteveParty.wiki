# Pétaroule

Un petit wagonnet vivant et grognon, chargé de TNT, comme un bouledogue. Nom anglais : **Boomcart**.

<img src="media/petaroule.jpg" width="800" alt="Deux Pétaroules dans une mine : l'un chargé de TNT, l'autre d'un tonneau de fusées">

| | |
|---|---|
| Vie | 12 (6 cœurs) |
| Où | puits de mine abandonnés (rarement), et très rarement dans les grottes autour ; toujours seul |
| Butin | 1 à 4 pépites de fer (+1 avec Butin), et sa charge s'il n'est pas allumé |
| Œuf d'apparition | <img src="media/petaroule-icone-oeuf.png" width="32"> onglet créatif **Steve Party : créatures** |

## Apparition

Sous terre dans l'Overworld, au moins 8 blocs sous le niveau de la mer, sans lumière du ciel, dans le noir (lumière des blocs 7 au plus). Surtout dans les puits de mine, où il a des rails pour rouler.

## Sa charge

- Il porte un **bloc de TNT** (par défaut) ou une **fusée de feu d'artifice** dans un tonneau. On la voit dans le wagonnet ; elle reste avec lui.
- **Le charger** : clic droit avec de la TNT ou une fusée. Il ouvre la gueule, l'engloutit et rend l'ancienne charge si c'était l'autre (une autre fusée s'échange aussi). La même charge : il ronchonne. Jamais quand il est allumé. Un Pétaroule chargé par un joueur ne disparaît plus.
- **« Nourris-moi »** : un joueur à moins de 5 blocs qui tient de la TNT ou une fusée, il ouvre grand la gueule.

<img src="media/petaroule-bouche.jpg" width="700" alt="Deux Pétaroules la gueule grande ouverte devant un joueur qui tient de la TNT">

## La patate chaude

<img src="media/petaroule-meche.jpg" width="560" alt="La mèche d'un Pétaroule chargé de fusées grésille">

1. **Briquet** : clic droit dessus, sa mèche s'allume. Il reste **8 s** avant qu'il saute.
2. Il **panique** et fonce en zigzag sur le joueur le plus proche (jusqu'à 32 blocs) qui n'est pas celui qui l'a allumé.
3. **Le relancer** : un autre joueur lui remet un coup de briquet. Il part vers quelqu'un d'autre et sa mèche rallonge, de moins en moins : **+3 s**, puis **+2 s**, puis **+1 s**, puis plus rien (« Relancé ! La mèche ne rallonge plus »). Il finit toujours par sauter.
4. **Jamais deux fois de suite** le même joueur : « Quelqu'un d'autre doit le relancer d'abord ! »
5. Tué pendant qu'il brûle, il saute aussitôt.

## L'explosion, selon sa charge

| Charge | Effet |
|---|---|
| TNT | une vraie explosion, comme celle d'un creeper : elle casse les blocs si la règle `mobGriefing` le permet, et blesse |
| Fusée | un feu d'artifice groupé au-dessus de lui : toutes les étoiles de sa fusée (forme, couleurs, fondu, traînée, scintillement) ; une fusée sans étoile donne une grosse boule de couleurs et une étoile. Une poussée sans danger ; aucun bloc cassé, personne n'est blessé |

<img src="media/petaroule-feu-artifice.jpg" width="640" alt="Un Pétaroule chargé de fusées éclate en confettis de couleurs">

## Sur les rails

<img src="media/petaroule-rails.jpg" width="640" alt="Deux Pétaroules sur une voie ferrée dans une mine">

- Sur un rail, il suit la voie comme un wagonnet, virages et pentes compris, et se donne une poussée de temps en temps.
- Les **rails de propulsion** alimentés l'accélèrent, éteints ils le freinent ; les pentes le ralentissent en montée et l'accélèrent en descente.
- Les **rails détecteurs** le voient passer.
- Au bout de la voie, il descend des rails ; contre un rail qui ne se raccorde pas, il s'arrête.
- Hors des rails, il roule un peu au hasard.
- **Jamais monté** : personne n'y entre, et il n'entre dans rien (wagonnet, bateau).

## Caractère

Grognon : il **rugit** quand un joueur s'approche à moins de 3 blocs, quand un joueur le frappe, ou quand on lui redonne la charge qu'il a déjà.

## Sur le plateau

C'est l'acteur de la [case Avancer / Reculer](Plateau-et-cases#case-avancer--reculer) : un **hologramme** (invulnérable, inerte, jamais sauvegardé) qui sort de la [Bulle d'apparition](Plateau-et-cases#bulle-dapparition) de la case ou du chemin. En avant, il roule derrière le pion, mèche allumée, et **explose** : le pion est propulsé en sautant de case en case. En arrière, il fonce sur le pion de face et le **percute** : le pion est projeté en arrière. Son explosion n'est qu'un spectacle (particules et sons) : aucun bloc cassé, personne de blessé. Il disparaît avec elle.

## Sons

Il ronchonne, encaisse, roule, engloutit sa charge, rugit, panique ; sa mèche s'allume et grésille ; le briquet crépite quand on ne peut pas le relancer ; il éclate. Chaque son a son sous-titre.
