# Interface

## Écran principal

| Zone | Contenu |
|---|---|
| En-tête | Titre, version |
| Porte des étoiles | Rendu de la porte (voir [Porte des étoiles](Porte-des-etoiles)) et rappel des raccourcis de démonstration |
| Commandes | Composer, Répertoire, Diagnostic, Télémétrie, Paramètres, Quitter |
| Destinations | Champ de recherche et liste des destinations (données provisoires) |
| Barre de statut | Dernier message (coloré selon le niveau), état de la porte (au repos, numérotation, vortex établi, fermeture), heure locale |

Les boutons des modules non encore développés affichent un avertissement dans la barre
de statut. La recherche filtre déjà la liste provisoire (nom ou désignation, sans tenir
compte de la casse).

## Thème (`ui/Theme.hpp`)

Toutes les couleurs et dimensions sont centralisées : fond bleu nuit quadrillé, cadres
bleus aux coins biseautés, accents ambre, vert (succès), jaune (avertissement) et
rouge (danger). Police unique : *Share Tech Mono*.

## Widgets

Tous dérivent de `ui::Widget` (bornes, activé, visible, focus). `handleEvent` renvoie
`true` si l'événement est consommé.

| Widget | Rôle | Interactions |
|---|---|---|
| `Panel` | Cadre avec bandeau de titre ; `contentArea()` donne la zone utile | — |
| `Button` | Bouton aux styles `Normal`, `Accent`, `Danger` | Clic gauche (validé au relâchement sur le bouton) |
| `ListBox` | Liste défilante, libellé + détail aligné à droite | Clic, double-clic, molette, ↑ ↓ Page↑ Page↓ Début Fin, Entrée |
| `TextField` | Saisie d'une ligne | Clic pour le focus, ← → Début Fin, Retour arrière, Suppr, Entrée, Échap |
| `StatusBar` | Message avec niveau (`Info`, `Success`, `Warning`, `Error`), état, horloge | — |

Helpers (`ui/Draw.hpp`) : `utf8()` pour les chaînes françaises, `chamferedRect`,
`drawFrame`, `drawText` (centrage vertical sur la hauteur des capitales), `textWidth`, `elide`.
