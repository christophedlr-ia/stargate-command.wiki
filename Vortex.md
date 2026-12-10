# Gestion du vortex

## États de la porte (`control/GateController`)

| État | Affichage | Description |
|---|---|---|
| Idle | AU REPOS | Porte inactive |
| Dialing | NUMÉROTATION / ACTIVATION ENTRANTE | Encodage des chevrons |
| Failing | ÉCHEC DU VERROUILLAGE | Le dernier chevron ne se verrouille pas |
| Opening | OUVERTURE DU VORTEX | Formation de l'horizon (kawoosh) |
| Connected | VORTEX SORTANT / VORTEX ENTRANT | Vortex établi |
| Closing | FERMETURE | Dissipation de l'horizon |
| Maintenance | MAINTENANCE | Diagnostic ou réparation en cours (voir [Diagnostic](Diagnostic)) |

Chaque transition passe par le contrôleur, qui la notifie à l'interface.

## Registre des portes

Seules les portes du **registre interne** (le réseau, voir [Numérotation](Numerotation))
répondent. Le [Répertoire](Repertoire) n'est qu'une aide à la saisie : une adresse
enregistrée mais absente du registre échoue au dernier chevron. Si l'adresse est dans le
répertoire, c'est son nom qui s'affiche à la connexion.

## Durée de connexion

Un vortex ne peut pas être maintenu plus de **38 minutes**. Le compte à rebours s'affiche en
haut à gauche de la porte ; à zéro, le vortex se ferme. Le bouton **COUPER VORTEX** (ou
Échap) ferme un vortex sortant ou interrompt une numérotation.

La variable d'environnement `SGC_TIME_SCALE` accélère les durées simulées (38 minutes,
arrivées entrantes), pas les animations. Exemple : `SGC_TIME_SCALE=60 ./stargate-command`
ramène les 38 minutes à 38 secondes.

## Iris

Le bouton **FERMER L'IRIS / OUVRIR L'IRIS** manœuvre l'iris en titane (20 lames, 1,4 s). Il
est dessiné par-dessus l'horizon des événements. Rien ne passe tant qu'il n'est pas
**entièrement** fermé. Sans courant, il reste bloqué et se manœuvre à la main (voir
[Énergie](Energie)).

## Activations entrantes

Une activation non programmée survient au hasard toutes les 3 à 8 minutes de repos (accéléré
par `SGC_TIME_SCALE`). La touche **F2** en déclenche une immédiatement.

1. L'iris se ferme automatiquement (s'il y a du courant).
2. Les chevrons se verrouillent sans rotation de l'anneau ; l'origine reste inconnue.
3. 4 s après l'ouverture : réception du code d'identification.
   - Code connu : SG-1 (2-7-0-4), SG-3 (5-1-9-3), SG-7 (8-6-2-5), Tok'ra (3-4-0-8)
   - Code inconnu, ou aucun code
4. 12 s après l'ouverture : arrivée des voyageurs.

| Code | Iris ouvert | Iris fermé |
|---|---|---|
| Connu | L'équipe rentre à la base | Impacts sur l'iris : l'équipe n'a pas pu passer |
| Inconnu ou absent | Intrusion en salle d'embarquement | Impacts sur l'iris : intrusion repoussée |

5. 18 s après l'ouverture : la porte distante coupe le vortex.

Un vortex entrant ne peut pas être coupé depuis la base, et la porte est occupée pendant toute
l'activation (numérotation impossible).
