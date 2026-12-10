# Répertoire d'adresses

Le bouton **RÉPERTOIRE** ouvre la fenêtre **RÉPERTOIRE DES ADRESSES**, qui liste les destinations
connues : les symboles de l'adresse, puis dessous le nom donné à la destination ou, à défaut, sa
désignation.

## Utilisation

| Action | Effet |
|---|---|
| ↑ ↓ Page↑ Page↓ | Parcourt la liste |
| Saisie au clavier | Filtre la liste (voir [Recherche](#recherche)) |
| Double-clic, Entrée ou **COMPOSER** | Ferme la fenêtre et prépare le DHD avec l'adresse, sans lancer la numérotation ; refusé si la porte est en service |
| **AJOUTER** | Crée une destination ; l'adresse part de celle saisie au DHD si elle n'est pas déjà connue, modifiable au clavier de glyphes |
| **MODIFIER** | Modifie le nom, la désignation et l'adresse de la destination sélectionnée |
| **SUPPRIMER** | Le bouton devient **CONFIRMER** pendant 3 secondes : un second clic supprime |
| **FERMER** ou Échap | Ferme la fenêtre |

### Dialogue d'édition

Champs **Nom** (facultatif, 32 caractères) et **Désignation** (16 caractères). Sans désignation,
l'ordinateur en attribue une (par exemple P5M-901). Tab passe d'un champ à l'autre, Entrée enregistre, Échap annule. L'écran principal continue de fonctionner
derrière (une numérotation en cours n'est pas interrompue).

L'adresse se saisit sur un **clavier de glyphes** : un clavier d'ordinateur dont les lettres ont
été remplacées par les 39 constellations, en quatre rangées décalées.

- Un clic sur une touche ajoute le glyphe à l'adresse affichée au-dessus du clavier.
- Les glyphes déjà présents dans l'adresse sont allumés en ambre.
- La large touche **ORIGINE** (point d'origine) termine l'adresse.
- **RETOUR** retire le dernier glyphe, **VIDER** efface toute l'adresse.
- Le nom du glyphe survolé s'affiche sous le clavier.
- Un ajout interdit (doublon, adresse trop courte pour l'origine, adresse déjà terminée…) est
  refusé avec son explication.

Refus expliqués dans le dialogue : adresse invalide (voir
[Numérotation](Numerotation)), adresse déjà utilisée par une autre destination.

## Recherche

Le champ de recherche filtre sur le nom et la désignation, **sans tenir compte de la casse ni
des accents** (« destinee » trouve Destinée). La sélection suit la destination : elle est
conservée si celle-ci reste affichée, sinon la première de la liste est sélectionnée.

## Persistance

Le répertoire est enregistré à chaque modification dans :

- Linux : `$XDG_DATA_HOME/stargate-command/addresses.txt` (par défaut `~/.local/share/…`)
- Windows : `%APPDATA%\stargate-command\addresses.txt`

Format texte, une destination par ligne : `nom<TAB>désignation<TAB>indices des glyphes`
séparés par des espaces (voir l'ordre des glyphes dans [Porte des étoiles](Porte-des-etoiles)).
Les lignes commençant par `#` et les lignes invalides sont ignorées. L'écriture passe par un
fichier temporaire pour ne jamais corrompre le répertoire.

Sans fichier, le répertoire part des destinations du réseau par défaut. Supprimer le fichier
revient à ce répertoire initial.

## Connexion

Le répertoire ne rend pas une adresse joignable : seules les portes du registre interne
répondent (voir [Vortex](Vortex)). Il fournit seulement le nom affiché à la connexion.
