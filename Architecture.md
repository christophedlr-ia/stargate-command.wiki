# Architecture

## Arborescence

```
assets/fonts/      Police Share Tech Mono (OFL) et sa licence
src/main.cpp       Point d'entrée, gestion des erreurs fatales
src/core/          Application, scènes, ressources, utilitaires texte (recherche sans accents),
                   journal des événements, préférences, dossier de données
src/gfx/           Helpers de maillage procédural (triangles, anneaux, halos)
src/gate/          Rendu de la porte : glyphes, anneaux, chevrons, horizon des événements
src/audio/         Synthèse sonore et lecture des sons de la porte
src/control/       Contrôleur de porte (états, numérotation, vortex, activations entrantes),
                   sous-systèmes et pannes, programme de diagnostic, télémétrie,
                   alimentation électrique
src/dial/          Adresses, réseau de portes, répertoire
src/ui/            Thème, helpers de dessin, widgets (dont DHD)
src/scenes/        Écrans de l'application et dialogue d'édition des destinations
```

## Application (`core/Application`)

- Possède la fenêtre, les ressources et la pile de scènes.
- Tout est dessiné dans une **résolution logique fixe de 1600×900**. La vue est
  *letterboxée* : quand la fenêtre change de taille, des bandes noires préservent le ratio.
- Les événements souris sont convertis en coordonnées logiques **avant** d'être transmis
  aux scènes : les widgets n'ont jamais à se soucier de la taille réelle de la fenêtre.
- Boucle : événements → mise à jour (pas de temps variable, plafonné à 0,1 s) → rendu,
  limitée à 60 images/s.

## Scènes (`core/Scene`, `core/SceneStack`)

- Une scène implémente `handleEvent`, `update` et `draw`.
- Seule la scène du sommet reçoit les événements et les mises à jour.
- Une scène *overlay* (`isOverlay()`) laisse dessiner la scène située en dessous
  (prévu pour les boîtes de dialogue).
- `push`, `pop`, `replace` et `clear` sont différés et appliqués en fin de traitement, ce qui
  permet à une scène de se remplacer elle-même sans risque.

## Ressources (`core/Resources`)

Localise le dossier `assets/` et charge la police. Une erreur de chargement lève une
exception, affichée sur la sortie d'erreur par `main`.

## Rendu procédural (`gfx/Mesh`)

Fonctions qui ajoutent des triangles à un `sf::VertexArray` : segment épais, disque,
anneau coloré par sommet, halo dégradé (dessiné en mélange additif). Les angles sont mesurés
depuis le haut, dans le sens horaire. Les parties statiques sont construites une seule fois
(au changement de taille), les parties animées à chaque image.

## Porte (`gate/`)

Voir la page [Porte des étoiles](Porte-des-etoiles).

## Numérotation (`dial/`)

Voir les pages [Numérotation](Numerotation) et [Répertoire](Repertoire).

## Interface (`ui/`)

Voir la page [Interface](Interface).
