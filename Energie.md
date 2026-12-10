# Énergie

La porte consomme de l'électricité pour numéroter et maintenir un vortex, et la fourniture peut
faiblir ou s'arrêter. Le bouton **ÉNERGIE** affiche l'état de l'alimentation.

Les puissances sont en pourcentage de ce que demande l'ouverture d'un vortex à 7 symboles.

## Sources (`control/PowerSystem`)

| Source | Puissance | Rôle |
|---|---|---|
| Réseau électrique | 150 % | Couvre tous les besoins hors incident |
| Générateur au naquadah | 65 % | Secours, démarré à la main (8 s) : maintient un vortex à 7 symboles, mais ne suffit pas à l'ouvrir seul |
| Condensateurs | 1500 %·s | Comblent automatiquement tout manque (environ 25 s de vortex), se rechargent sur le surplus |

## Demande

| Situation | Puissance |
|---|---|
| Au repos | 2 % |
| Maintenance | 12 % |
| Numérotation sortante | 18 % + 6 % par chevron |
| Ouverture sortante | 100 % (8 symboles : 125 %, 9 symboles : 150 %) |
| Vortex sortant | 60 % (8 symboles : 75 %, 9 symboles : 90 %) |
| Activation entrante | 6 à 30 % : l'autre porte alimente le vortex |
| Mouvement motorisé de l'iris | + 4 % |

## Incidents

Un incident survient au hasard toutes les 20 à 40 minutes (fréquence réglable dans les
[Paramètres](Parametres), accélérée par la vitesse de simulation). La touche **F4** en déclenche
un immédiatement. L'alerte clignote dans l'en-tête.

| Incident | Effet | Retour à la normale |
|---|---|---|
| Baisse de tension | Réseau limité à 40 à 70 % | Automatique (1 à 3 min) |
| Délestage | Préavis de 30 s, puis réseau à 35 % | Automatique (3 à 6 min) |
| Surcharge | Disjoncteur ouvert : plus de réseau | Bouton **RÉARMER DISJONCTEUR** |
| Panne totale | Plus de réseau | Automatique (1 min 30 à 5 min) |

La panne cachée du transformateur principal ([Diagnostic](Diagnostic)) limite aussi le réseau à 45 %.

## Conséquences

- **Numérotation** : l'anneau ralentit ; sous la moitié de la puissance demandée pendant 2 s, elle
  est interrompue. Au dernier chevron, il faut pouvoir fournir la puissance d'ouverture pendant 6 s
  (condensateurs compris), sinon il ne se verrouille pas.
- **Vortex sortant** : sous-alimenté, il devient instable puis s'effondre (5 s sans aucun courant,
  plus lentement s'il en reste).
- **Vortex entrant** : il tient, quoi qu'il arrive.
- **Iris** : sans réseau ni générateur, il reste bloqué dans sa position, même à mi-course. Les
  condensateurs ne l'alimentent pas. Il ne se ferme donc plus automatiquement.
- **Diagnostic** : impossible sans courant.
- **Ambiance** : éclairage de secours rouge.

## Commande manuelle de l'iris

Sans courant, les boutons **FERMER IRIS (MANUEL)** et **OUVRIR IRIS (MANUEL)** du panneau
manœuvrent l'iris à la manivelle, en 10 s au lieu de 1,4 s. Lors d'une activation entrante, les
voyageurs arrivent 12 s après l'ouverture du vortex. Si les vérins sont en panne, la manivelle ne
tourne pas non plus.
