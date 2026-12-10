# Diagnostic de la porte

Le bouton **DIAGNOSTIC** affiche le panneau « DIAGNOSTIC DE LA PORTE » à la place
du DHD.

## Pannes simulées (`control/GateSystems`)

La porte s'use : une panne cachée survient au hasard toutes les 15 à 40 minutes (accéléré par
`SGC_TIME_SCALE`, voir [Vortex](Vortex)). La touche **F3** en injecte une immédiatement.

| Système | Symptôme |
|---|---|
| Alimentation (transformateur principal) | Le dernier chevron ne se verrouille pas : « puissance insuffisante pour établir le vortex » |
| Moteur de l'anneau | Numérotation impossible : « Anneau bloqué » |
| Verrou d'un chevron (9 positions) | Échec au chevron qui utilise cette position : « verrou défectueux » |
| Iris | L'iris ne répond plus, même à la fermeture automatique d'une activation entrante |
| Capteurs | Le code d'identification d'une activation entrante est illisible |

Une panne reste inconnue tant qu'un diagnostic ne l'a pas détectée.

## Programme de diagnostic (`control/Diagnostic`)

**LANCER LE DIAGNOSTIC** (porte au repos et alimentée, voir [Énergie](Energie)) passe la porte en état **MAINTENANCE**
(numérotation et activations entrantes impossibles) et exécute les tests sur la porte réelle :

1. **Alimentation** : contrôle du transformateur (2,5 s)
2. **Moteur de rotation** : l'anneau tourne d'un tiers de tour
3. **Verrous des 9 chevrons** : chaque chevron s'engage à son tour ; un chevron défectueux reste éteint
4. **Iris** : cycle complet fermeture/ouverture, en revenant à la position de départ
5. **Capteurs** : contrôle du récepteur de codes (2 s)

Chaque test passe de EN ATTENTE à EN COURS puis OK ou DÉFAUT (avec le détail, par exemple
« positions 3, 5 »). Une barre de progression suit l'avancement et un rapport conclut.

## Réparation

**RÉPARER** traite les pannes détectées l'une après l'autre (3 s chacune), en maintenance.
Les pannes non détectées ne sont pas réparées : en cas de doute, relancer le diagnostic.
