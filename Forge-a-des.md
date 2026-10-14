# Forge à dés

La Forge à dés (Dice Forge) grave des dés sur mesure : vous choisissez les faces et leur poids, elle produit les dés en boucle, à la main, par entonnoirs ou à la redstone.

<img src="media/forge-interface.jpg" width="480" alt="L'interface : faces en anneau, 4 fragments, faces vierges, sortie">

## Obtenir

- **Forge à dés** : 1 forge. Se casse à la pioche et se récupère.

  | | | |
  |---|---|---|
  | | [Party Star](Etoiles#party-star) | |
  | obsidienne | haut fourneau | obsidienne |
  | obsidienne | lingot de netherite | obsidienne |
- **Noyau de gravité** : obsidiennes pleureuses, 4 fragments d'étoile noirs et un noyau lourd, voir [[Étoiles|Etoiles]].

## 1. Poser la forge et insérer le noyau

- Sans noyau, la forge ne produit rien : l'interface le signale.

- **Insérer** : clic droit sur la forge avec un **Noyau de gravité**, ou le poser dans l'emplacement central de l'interface (un entonnoir peut aussi l'y mettre). 1 noyau consommé, le surplus ressort.
- Le noyau s'enfonce dans la forge (**1,5 s**), puis s'élève : voir [5. Le noyau monte](#5-le-noyau-monte).

## 2. Remplir l'interface

Clic droit sur la forge : l'interface s'ouvre.

| Emplacement | Nombre | Accepte | Consommé ? |
|---|---|---|---|
| Anneau de **faces** | 12 | [faces de dé](Des#faces-de-dé) (vierge comprise) et [faces spéciales](Des#faces-spéciales) | **non** : ce sont les faces du dé |
| [**Fragments d'étoile**](Etoiles) | 4, autour du noyau | fragments d'étoile | 1 par dé et par emplacement, **sauf le noir** |
| **Faces vierges** | 1 | Face de dé vierge | 1 par emplacement de face utilisé |
| [**Modules**](Des#modules-de-dé) | 4, autour du vortex | objets module de dé | **non** : chaque dé reçoit les modules présents (la quantité placée) |
| **Sortie** | 1 | — (la forge seule) | — |
| Centre | 1 | Noyau de gravité, puis bouton **FORGER** | — |

- **Faces** : au moins **1**, au plus **12** emplacements. Le **nombre d'objets** d'une pile est le **poids** de la face : une pile de 10 « 3 » et une pile de 1 « 6 » → le 3 sort 10 fois sur 11. Survoler une face affiche son poids et sa chance, par ex. « Poids 10 : 90.9 % de chances par lancer ».
- **Fragments** : les 4 emplacements doivent être remplis, de **couleurs toutes différentes**. Le **noir** peut être répété, et n'est **jamais consommé**.
- **Faces vierges** : un dé demande autant de faces vierges que d'emplacements de face utilisés (6 faces placées = 6 vierges par dé, quels que soient les poids).
- La sortie montre un **aperçu** du dé à venir. Elle reçoit jusqu'à 64 dés identiques.

## 3. Forger

- **Cliquer sur le noyau** (FORGER) : la production démarre en **boucle**. Un dé toutes les **5 s**.
- À chaque dé : consomme les faces vierges et 1 fragment de chaque emplacement non noir, puis pose le dé en sortie.
- Changer les faces pendant la boucle change le **dé suivant**.
- La boucle s'arrête : clic sur le noyau, ou dès qu'il manque quelque chose. Sortie pleine : elle attend à 100 % sans s'arrêter.
- **Fantômes** : la forge retient les fragments et faces vierges utilisés. Quand ils manquent, leur silhouette reste affichée (« Manquant : … »). Maj + clic remplit d'abord ces emplacements.
- Rien n'est consommé tant qu'un dé n'est pas terminé.

| Message | Cause |
|---|---|
| Insérez d'abord un noyau de gravité | pas de noyau |
| Placez au moins une face de dé | anneau vide |
| Placez des fragments d'étoile dans les 4 emplacements | un emplacement de fragment vide |
| Chaque couleur de fragment doit être différente | deux fragments de même couleur (hors noir) |
| Chaque dé demande N faces vierges | pas assez de faces vierges |
| L'emplacement de sortie est plein ou contient un autre dé | sortie pleine, ou dé différent en sortie |

## 4. Automatiser

<img src="media/forge-automatisation.jpg" width="400" alt="Entonnoirs, levier et comparateur autour de la forge">

- **Entonnoirs** (dessus et côtés) : comme un coffre, chaque objet valide va dans un emplacement libre. Les faces vierges ne vont **que** dans leur emplacement (jamais sur l'anneau).
- **Entonnoir dessous** : ne retire que les dés de la sortie.
- **Redstone** :
  - Alimentée = production **activée**. Front montant : démarre. Front descendant : arrête.
  - Tant qu'elle est alimentée, une boucle arrêtée par manque **repart seule** une fois réapprovisionnée.
  - Arrêtée à la main (clic sur le noyau) pendant qu'elle est alimentée : elle ne repart qu'au prochain front montant.
- **Comparateur** : remplissage de la sortie. 0 si vide, sinon 1 + 14 × (dés / 64) (1 dé → 1, 64 dés → 15).

## 5. Le noyau monte

<img src="media/forge-noyau-hauteurs.jpg" width="660" alt="Le noyau posé, à mi-hauteur, puis au plus haut">

*Noyau posé (0 fragment) → mi-hauteur → au plus haut (niveau maximal).*

- Une fois inséré, le noyau flotte **0,5 bloc** au-dessus de la forge, puis monte avec les fragments présents.
- Hauteur = **16 blocs** × (fragments / 256). Un fragment **noir compte pour 64**. Plafond : **256** (4 piles pleines de couleur, ou 4 fragments noirs).
- **Niveau maximal** = noyau au plus haut (16 blocs au-dessus de sa base). Une forge à ce niveau **garantit une [[Éphéméride|Ephemeride]]** les nuits de pleine lune.
- Les Mulas vivent et dansent autour d'une forge qui a son noyau : voir [[Mula et Forge|Mula-et-Forge]].

## 6. L'attraction

<img src="media/forge-attraction.jpg" width="400" alt="Poules et objets en orbite autour du noyau levé">

- Le noyau levé **attire** ce qui l'entoure comme une petite planète : entités et objets au sol filent vers lui puis **tournent en orbite** à **2,5 blocs**, à sa hauteur.
- Portée et force grandissent avec la hauteur : jusqu'à **32 blocs** au plus haut. Plus faible en s'éloignant, nulle au bord.
- Dans le champ, on ne prend **pas de dégâts de chute**.
- **Résister** : l'armure pèse. Armure + robustesse / 32 : une **armure complète en netherite** (20 + 12) n'est plus attirée du tout. Les grosses entités (plus grandes qu'un joueur) sont moins attirées. Une force assez forte (élytres, recul…) libère.
- **Jamais attirés** : spectateurs, entités montées, [[Mulas|Mula]], [[pions|Pions]].

## 7. Retirer ou faire exploser le noyau

- **Retirer** : **accroupi**, **mains vides**, clic droit sur la forge. Le noyau revient dans l'inventaire (ou tombe au sol). Une production en cours s'arrête **sans rien perdre**. Impossible pendant l'insertion (« Le cœur de gravité se met encore en place… »).
- **Faire exploser** : un joueur frappe le noyau en l'air (coup, flèche ou autre projectile qu'il a lancé). Rien d'autre ne le fait exploser : ni explosion (TNT, Nuke, noyau voisin), ni feu, ni monstre.
  - petite explosion (puissance 2) qui blesse mais **ne casse aucun bloc** ;
  - tout ce qui est à **8 blocs** est projeté, d'autant plus fort qu'il est proche ;
  - le **noyau est perdu**, la forge revient au repos ; son contenu est conservé ;
  - les Mulas de la forge (au plus 64) éclatent aussi et s'envolent au loin, **sans fragments** ([[Mula et Forge|Mula-et-Forge]]).
- **Casser la forge** : elle lâche tout son contenu **et** son noyau.
- **Astuces** : pris dans l'orbite sans armure ? Une flèche dans le noyau vous libère, mais le noyau est perdu. Le retirer accroupi est gratuit.
