# Audio

Tous les sons sont **calculés en code** au démarrage (`audio/Synth`) : aucun fichier audio.
La touche **M** coupe ou rétablit le son.

## Synthèse (`audio/Synth`)

Échantillons mono 16 bits à 44,1 kHz, construits à partir de quelques briques :

- oscillateurs (sinus, carré par harmoniques impaires) ;
- bruit blanc déterministe (identique à chaque lancement) et filtres passe-bas ;
- enveloppes (attaque, décroissance exponentielle) ;
- « coups » mécaniques : sinus grave dont la hauteur chute ;
- résonance métallique : partiels inharmoniques qui s'éteignent.

Les boucles sont rendues continues par un fondu enchaîné entre leur fin et leur début. Une
saturation douce arrondit les crêtes.

## Sons

| Son | Déclenchement |
|---|---|
| Rotation de l'anneau (boucle) | Tant que l'anneau tourne (numérotation, diagnostic) |
| Verrouillage d'un chevron | Chaque chevron qui se verrouille, y compris pendant le diagnostic |
| Échec de verrouillage | Entrée dans l'état ÉCHEC DU VERROUILLAGE |
| Kawoosh | Ouverture de l'horizon des événements |
| Bourdonnement du vortex (boucle) | Tant que le vortex est établi |
| Effondrement | Fermeture du vortex |
| Iris | Chaque manœuvre de l'iris |
| Impact sur l'iris | Voyageurs arrêtés par l'iris fermé (voir [Vortex](Vortex)) |
| Klaxon (boucle) | Activation entrante, jusqu'à l'établissement du vortex |
| Touche du DHD | Symbole saisi, bouton central |
| Buzz d'erreur | Saisie refusée |

## Lecture (`audio/AudioEngine`, `audio/GateSounds`)

- `AudioEngine` joue chaque son ponctuel sur 3 voix (les chevrons peuvent se chevaucher) et
  fait entrer ou sortir les boucles en fondu (0,2 s). Le volume général est fixé à 70 %, il sera
  réglable dans les paramètres (F9).
- `GateSounds` observe la porte à chaque image (rotation, chevrons verrouillés, état du
  contrôleur, horizon, iris) et déclenche les sons sur les changements. Le contrôleur n'a pas
  besoin de connaître l'audio, sauf pour les impacts sur l'iris (rappel dédié).
