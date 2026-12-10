# Journal des événements

Le bouton **JOURNAL** affiche le panneau « JOURNAL DES ÉVÉNEMENTS » à la place du DHD.

## Contenu (`core/EventLog`)

Chaque message de la barre d'état est aussi enregistré dans le journal, avec :

- l'heure ;
- le niveau : INFO, SUCCÈS, ALERTE ou ERREUR ;
- le module d'origine :

| Module | Exemples |
|---|---|
| PORTE | Chevrons, vortex, iris, activations entrantes, codes d'identification |
| ÉNERGIE | Incidents électriques, générateur, condensateurs |
| DIAGNOSTIC | Tests, défauts trouvés, réparations |
| RÉPERTOIRE | Choix, ajout, modification, suppression de destinations |
| JOURNAL | Export |
| SYSTÈME | Démarrage, saisie au DHD, pannes injectées (F3) |

Le journal garde les 1000 derniers événements, en mémoire uniquement : il repart à vide au
lancement suivant.

## Panneau

- La liste défile automatiquement sur les derniers événements. La molette remonte dans
  l'historique, et le défilement automatique reprend une fois revenu en bas.
- Les boutons **INFO**, **SUCCÈS**, **ALERTE** et **ERREUR** affichent ou masquent un niveau
  (surligné quand il est affiché).
- Les textes trop longs sont tronqués à l'écran ; l'export contient le texte complet.

## Export

**EXPORTER** écrit les événements **affichés** (filtres appliqués) dans
`journal-AAAA-MM-JJ-HHMMSS.txt`, dans le même dossier que le répertoire
(`~/.local/share/stargate-command/` sous Linux, `%APPDATA%\stargate-command\` sous Windows).

Format : une ligne d'en-tête commençant par `#`, puis une ligne par événement :
`date heure<TAB>niveau<TAB>module<TAB>texte`.
