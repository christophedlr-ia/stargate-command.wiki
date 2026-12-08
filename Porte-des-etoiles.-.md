# Porte des étoiles (rendu)

La porte est entièrement dessinée par le code (`src/gate/`), sans aucune image. Toutes les
dimensions sont des fractions du rayon extérieur passé à `GateView::setGeometry()`.

## Structure

| Élément | Rayons (× R) | Détail |
|---|---|---|
| Anneau extérieur | 0,885 → 1,0 | Biseau éclairé en haut à gauche, rainures tous les 10°, blocs décoratifs entre les chevrons |
| Piste des symboles | 0,695 → 0,86 | **Tourne** ; 39 glyphes orientés vers l'extérieur, séparateurs |
| Bord intérieur | 0,635 → 0,695 | Marche, face et lèvre sombre |
| Horizon des événements | 0 → 0,635 | Vide (fond) quand la porte est fermée |
| Chevrons | 0,87 → 1,08 | 9 logements avec lampe en V |

L'éclairage est simulé : la couleur de chaque sommet dépend de son angle par rapport à
une lumière venant du haut à gauche. Les couleurs et proportions sont dans `gate/GateTheme.hpp`.

## Glyphes (`gate/Glyphs`)

39 constellations stylisées, décrites comme des tracés (polylignes) dans un carré
normalisé [-1, 1]. Des « étoiles » sont dessinées à chaque sommet. Le glyphe 0 est le
**point d'origine** (pyramide surmontée du soleil).

Ordre sur l'anneau : Point d'origine, Cratère, Vierge, Bouvier, Centaure, Balance,
Tête du Serpent, Règle, Scorpion, Couronne australe, Écu de Sobieski, Sagittaire, Aigle,
Microscope, Capricorne, Poisson austral, Petit Cheval, Verseau, Pégase, Sculpteur,
Poissons, Andromède, Triangle, Bélier, Persée, Baleine, Taureau, Cocher, Éridan, Orion,
Petit Chien, Licorne, Gémeaux, Hydre, Lynx, Cancer, Sextant, Petit Lion, Lion.

`appendGlyph()` dessine un glyphe à n'importe quelle position, taille et rotation (il
servira aussi au DHD en F2).

## Chevrons

Les emplacements sont numérotés de 0 (chevron maître, en haut) à 8, dans le sens horaire,
tous les 40°.

- `engageChevron(slot)` : le chevron maître s'enfonce et s'allume, le glyphe situé dessous
  brille, puis le chevron de l'emplacement se verrouille (0,9 s). Enclencher l'emplacement 0
  verrouille le maître lui-même.
- `chevronSlot(i, longueur)` donne l'emplacement du i-ème symbole d'une adresse de 7 à 9
  symboles : emplacements 1, 2, 3 (droite), 6, 7, 8 (gauche), puis 4, 5 (bas). Le dernier
  symbole verrouille toujours le chevron maître.
- `setChevronLocked()`, `resetChevrons()`, `chevronState()`, `isEngaging()`.

## Rotation

- `rotateToGlyph(glyphe, sens)` amène le glyphe sous le chevron maître, dans le sens horaire
  ou antihoraire. Le mouvement accélère puis décélère (courbe sinusoïdale) ; la durée vaut
  0,5 s + 1 s par 110°.
- `rotateBy(n)` tourne de n positions ; `glyphAtTop()` donne le glyphe sous le chevron maître.

## Horizon des événements (`gate/EventHorizon`)

Maillage polaire (40 anneaux × 120 secteurs) dont les couleurs sont recalculées à chaque
image à partir de sommes de sinusoïdes : ondulations concentriques, interférences, bord
plus lumineux.

| État | Animation |
|---|---|
| `Opening` (2,2 s) | Éclair au centre, puis le vortex instable jaillit **au-delà de l'anneau** avec un bord irrégulier, et retombe dans l'horizon |
| `Open` | Surface ondulante |
| `Closing` (1 s) | L'horizon se contracte vers le centre et s'éteint dans un dernier éclair |

`open()`, `close()`, `forceClose()` (sans animation), `state()`, `isActive()`.

## Démonstration temporaire

En attendant la numérotation (F2), l'écran principal propose des raccourcis (cliquer
d'abord sur la porte si le champ de recherche a le focus) :

| Touche | Action |
|---|---|
| D | Numérote une adresse aléatoire de 7 symboles, puis ouvre le vortex |
| C | Enclenche le prochain chevron éteint |
| V | Ouvre ou ferme le vortex |
| ← / → | Tourne l'anneau d'un glyphe |
| R | Éteint les chevrons et coupe le vortex |
