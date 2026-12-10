# Interface

## Écran principal

| Zone | Contenu |
|---|---|
| En-tête | Titre, version, alerte électrique |
| Porte des étoiles | Rendu de la porte (voir [Porte des étoiles](Porte-des-etoiles)) et, dessous, les 9 cases de l'adresse saisie ou en cours de numérotation |
| Commandes (3 colonnes) | Composer (affiche le DHD), Répertoire (ouvre la fenêtre du [Répertoire](Repertoire)), Journal (affiche le [Journal](Journal)), Diagnostic (affiche le [Diagnostic](Diagnostic)), Télémétrie (affiche la [Télémétrie](Telemetrie)), Énergie (affiche l'[Énergie](Energie)), Paramètres (affiche les [Paramètres](Parametres)), Quitter, Couper vortex, Fermer/Ouvrir l'iris |
| Panneau latéral | Composition manuelle (DHD, Effacer, Abandon) au démarrage, ou le module choisi dans les commandes |
| Barre de statut | Dernier message (coloré selon le niveau), état de la porte (au repos, numérotation, échec du verrouillage, ouverture du vortex, vortex établi, fermeture), heure locale |

Les boutons des modules non encore développés affichent un avertissement dans la barre
de statut. La recherche est décrite dans la page [Répertoire](Repertoire).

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
| `ListBox` | Liste défilante, libellé + détail aligné à droite, ligne de glyphes facultative au-dessus | Clic, double-clic, molette, ↑ ↓ Page↑ Page↓ Début Fin, Entrée |
| `TextField` | Saisie d'une ligne | Clic pour le focus, ← → Début Fin, Retour arrière, Suppr, Entrée, Échap |
| `DhdWidget` | DHD virtuel, voir [Numérotation](Numerotation) | Clic, flèches, Espace, Entrée, Retour arrière, Échap |
| `AddressDisplay` | 9 cases d'adresse : saisie, verrouillée, refusée | — |
| `GlyphKeyboard` | Clavier de glyphes du dialogue d'édition, voir [Répertoire](Repertoire) | Clic |
| `StatusBar` | Message avec niveau (`Info`, `Success`, `Warning`, `Error`), état, horloge | — |

Helpers (`ui/Draw.hpp`) : `utf8()` pour les chaînes françaises, `chamferedRect`,
`drawFrame`, `drawText` (centrage vertical sur la hauteur des capitales), `textWidth`, `elide`.

## Raccourcis clavier

| Touche | Action |
|---|---|
| Échap | Interrompt une numérotation, ferme un vortex sortant, annule le dialogue d'édition, ferme le répertoire |
| Lettres, ↑ ↓ Page↑ Page↓, Entrée | Fenêtre du [Répertoire](Repertoire) |
| M | Coupe ou rétablit le son |
| F2 | Déclenche une activation entrante ([Vortex](Vortex)) |
| F3 | Injecte une panne cachée ([Diagnostic](Diagnostic)) |
| F4 | Déclenche un incident électrique ([Énergie](Energie)) |
| Flèches, Espace, Entrée, Retour arrière | DHD quand il a le focus ([Numérotation](Numerotation)) |
| Tab, Entrée | Dialogue d'édition d'une destination ([Répertoire](Repertoire)) |
