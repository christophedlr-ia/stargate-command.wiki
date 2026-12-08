# Contribuer

## Branches

- Une branche par feature : `feature/<nom>`.
- Une fois la feature terminée : push de la branche, réintégration dans `main` par
  **squash commit**, push, mise à jour du wiki.

## Issues

- Chaque fonctionnalité ou bug fait l'objet d'une ou plusieurs issues, rattachées au
  milestone de la feature.
- Labels exclusifs : `Type/*` (Feature, Bug, Enhancement, Chore, Documentation),
  `Priority/*` (Critical, High, Medium, Low).
- Les bugs non critiques et non bloquants reçoivent `Status/Suspended` : on décide à la
  review de la feature lesquels sont corrigés dans la suivante.

## Commits

Format Angular, en anglais : `type(scope): title (#issue)`.

Types : `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `test`, `style`.

Le commit de squash reprend un titre court de la feature avec ses issues ; le détail
des changements est dans le corps du message, suivi de `Closes #n`.

## Langues

Interface et wiki en français ; code, commentaires et commits en anglais.
