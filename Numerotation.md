# Numérotation manuelle

## Utilisation

1. Cliquer sur **COMPOSER** : le panneau latéral affiche le DHD. Le
   [Répertoire](Repertoire) peut aussi y charger l'adresse d'une destination connue.
2. Saisir les symboles sur le DHD, à la souris ou au clavier. Ils s'affichent dans les cases
   sous la porte.
3. Terminer par le **point d'origine** (pyramide) : le bouton central s'allume.
4. Appuyer sur le **bouton central** (ou Entrée) pour lancer la numérotation.
5. **ABANDON** (ou Échap) interrompt la numérotation ou coupe le vortex établi.

**EFFACER** vide l'adresse ; Retour arrière retire le dernier symbole. L'adresse reste affichée
après un échec ou une coupure, pour pouvoir la recomposer.

## DHD (`ui/DhdWidget`)

39 touches réparties sur deux couronnes (20 à l'extérieur : glyphes 0 à 19 ; 19 à l'intérieur :
glyphes 20 à 38) autour du bouton central. Les touches de l'adresse saisie sont allumées en
ambre ; le bouton central rougeoie quand l'adresse est prête et pulse pendant la numérotation.

| Clavier (DHD actif) | Action |
|---|---|
| ← / → | Touche précédente / suivante sur la couronne |
| ↑ / ↓ | Changer de couronne (vers l'extérieur / l'intérieur, puis le bouton central) |
| Espace | Appuyer sur la touche sélectionnée |
| Entrée | Lancer la numérotation |
| Retour arrière | Retirer le dernier symbole |
| Échap | Abandon |

Le DHD reçoit le focus à l'ouverture du panneau, et quand on clique dessus.

## Règles d'adresse (`dial/Address`)

- 7 à 9 symboles, **point d'origine compris, en dernier**.
- 7 symboles : destination de la galaxie ; 8 : autre galaxie ; 9 : adresse spéciale.
- Un symbole n'apparaît qu'une fois.
- L'adresse de la porte locale ne peut pas être composée.

Les saisies refusées sont expliquées dans la barre de statut, et les cases clignotent en rouge.

## Séquence (`control/GateController`)

Pour chaque symbole : l'anneau tourne jusqu'au glyphe (le sens alterne à chaque symbole) et marque
une pause de 1,2 s à l'arrêt, le
chevron maître s'enclenche, puis le chevron correspondant se verrouille et la case passe en
ambre sous la porte.

| État | Description |
|---|---|
| `Idle` | Au repos |
| `Dialing` | Numérotation en cours |
| `Failing` | Aucune porte ne répond : le chevron maître s'enclenche mais **le dernier chevron ne se verrouille pas**, puis tous les chevrons se libèrent |
| `Connecting` | Ouverture du vortex |
| `Connected` | Vortex établi ; la destination s'affiche sous la porte (« VERS … ») |
| `Closing` | Fermeture du vortex, puis retour au repos |

## Réseau de portes (`dial/GateNetwork`)

Réseau par défaut : l'adresse locale et 16 destinations (dont Atlantis, 8 symboles, et
Destinée, 9 symboles). Il initialise le [Répertoire](Repertoire). Seules les portes de ce registre
répondent ; une adresse absente mène à l'échec du dernier chevron (voir [Vortex](Vortex)).

Exemple pour tester, **Abydos** : Petit Cheval, Balance, Poisson austral, Couronne australe, Sextant,
Baleine, Point d'origine.
