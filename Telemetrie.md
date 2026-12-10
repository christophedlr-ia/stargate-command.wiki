# Télémétrie

Le bouton **TÉLÉMÉTRIE** affiche le panneau de télémétrie à la place du DHD. Les mesures
sont calculées en permanence, même panneau fermé.

## Mesures (`control/Telemetry`)

| Mesure | Plage | Alerte | Danger |
|---|---|---|---|
| Énergie | 0 à 100 % | > 85 % | > 95 % |
| Température | 0 à 120 °C | > 75 °C | > 95 °C |
| Stabilité du vortex | 0 à 100 % | < 80 % | < 60 % (seulement vortex établi) |

Chaque mesure suit une valeur cible selon l'état de la porte, avec un temps de réponse
(rapide pour l'énergie, lent pour la température) et un léger bruit :

| Situation | Énergie | Température | Stabilité |
|---|---|---|---|
| Au repos | 2 % | 22 °C | 0 % |
| Numérotation sortante | 18 % + 6 % par chevron | 32 °C + 2 °C par chevron | 0 % |
| Activation entrante | faible (alimentée par l'autre porte) | modérée | |
| Ouverture sortante (kawoosh) | 100 % | 70 °C | 70 % |
| Vortex sortant | 60 % | 62 °C | 98 % |
| Vortex entrant | 12 % | 45 °C | 98 % |
| Maintenance | 12 % | 30 °C | 0 % |

- Pendant les 5 dernières minutes d'un vortex, la stabilité baisse jusqu'à 63 %.
- L'énergie affichée est celle réellement fournie à la porte (voir [Énergie](Energie)) ; un
  vortex sous-alimenté perd sa stabilité.
- Les vérins de l'iris ajoutent 4 % d'énergie pendant qu'il bouge.
- Une panne d'alimentation (voir [Diagnostic](Diagnostic)) chauffe le
  transformateur de 18 °C, réduit la stabilité de 25 points et rend les mesures erratiques.

## Affichage

- **Jauges** : arc de 240° par mesure, aiguille, zones d'alerte (jaune) et de danger (rouge)
  marquées sur le bord ; la valeur change de couleur en alerte ou en danger.
- **Courbes** : historique glissant de 60 s (un point toutes les 0,25 s), les trois mesures
  normalisées sur leur plage. Le trait sous le nom de chaque jauge donne la couleur de sa courbe.
