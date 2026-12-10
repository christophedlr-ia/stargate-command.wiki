# Paramètres

Le bouton **PARAMÈTRES** affiche le panneau des réglages. Chaque ligne se règle avec les
boutons **<** et **>** ; le changement est appliqué et enregistré immédiatement.
**VALEURS PAR DÉFAUT** rétablit tous les réglages.

| Réglage | Valeurs | Défaut | Effet |
|---|---|---|---|
| Résolution | 1280 x 720, 1600 x 900, 1920 x 1080, 2560 x 1440, 3840 x 2160 (celles qui tiennent à l'écran) | 1600 x 900 | Taille de la fenêtre |
| Plein écran | OUI / NON | NON | Plein écran à la résolution du bureau |
| Volume | 0 à 100 %, par pas de 10 | 70 % | Volume général ([Audio](Audio)) |
| Son | ACTIVÉ / COUPÉ | ACTIVÉ | Même effet que la touche M |
| Vitesse de simulation | x1, x2, x5, x10, x60 | x1 | Accélère les durées simulées (38 minutes, arrivées, pannes), pas les animations |
| Activations entrantes | JAMAIS, RARES (8 à 15 min), NORMALES (3 à 8 min), FRÉQUENTES (1 à 3 min) | NORMALES | Délai de repos entre deux activations ([Vortex](Vortex)) |
| Pannes aléatoires | OUI / NON | OUI | Usure aléatoire ([Diagnostic](Diagnostic)) ; F3 fonctionne toujours |
| Incidents électriques | JAMAIS, RARES (40 à 80 min), NORMAUX (20 à 40 min), FRÉQUENTS (8 à 15 min) | NORMAUX | Pannes de courant ([Énergie](Energie)) ; F4 fonctionne toujours |

L'interface est dessinée dans une résolution logique fixe de 1600 x 900, mise à l'échelle avec
des bandes noires si besoin : la résolution ne change que la netteté et la taille de la fenêtre.
Le changement d'affichage recrée la fenêtre au début de l'image suivante.

La variable d'environnement `SGC_TIME_SCALE` reste prioritaire sur la vitesse de simulation.

## Fichier

`settings.txt` dans le dossier de données (`~/.local/share/stargate-command/` sous Linux,
`%APPDATA%\stargate-command\` sous Windows), chargé au démarrage :

```
# stargate-command settings
width = 1600
height = 900
fullscreen = 0
volume = 70
muted = 0
time_scale = 1
arrivals = 2
random_faults = 1
power_incidents = 2
```

`arrivals` et `power_incidents` : 0 jamais, 1 rares, 2 normales, 3 fréquentes. Les clés inconnues et les valeurs
invalides sont ignorées. Supprimer le fichier rétablit les valeurs par défaut.
