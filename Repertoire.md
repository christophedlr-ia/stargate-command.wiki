# Répertoire d'adresses

Le panneau **RÉPERTOIRE DES ADRESSES** (bouton **RÉPERTOIRE**) liste les destinations connues.

## Utilisation

| Action | Effet |
|---|---|
| Sélectionner une destination | Son adresse est chargée : elle s'affiche sous la porte et sur le DHD |
| **NUMÉROTER**, double-clic ou Entrée | Numérote l'adresse chargée |
| **AJOUTER** | Crée une destination avec l'adresse actuellement saisie (DHD ou sélection) |
| **MODIFIER** | Modifie le nom et la désignation de la destination sélectionnée ; l'adresse enregistrée est l'adresse chargée, éventuellement retouchée sur le DHD entre-temps |
| **SUPPRIMER** | Le bouton devient **CONFIRMER** pendant 3 secondes : un second clic supprime |

Pour changer l'adresse d'une destination : la sélectionner, passer sur **COMPOSER**, retoucher
l'adresse au DHD, revenir au **RÉPERTOIRE** puis **MODIFIER**.

### Dialogue d'édition

Champs **Nom** (obligatoire, 32 caractères) et **Désignation** (16 caractères). Tab passe d'un
champ à l'autre, Entrée enregistre, Échap annule. L'écran principal continue de fonctionner
derrière (une numérotation en cours n'est pas interrompue).

Refus expliqués dans le dialogue : nom vide, adresse invalide (voir
[Numérotation](Numerotation)), adresse déjà utilisée par une autre destination.

## Recherche

Le champ de recherche filtre sur le nom et la désignation, **sans tenir compte de la casse ni
des accents** (« destinee » trouve Destinée). La sélection suit la destination : elle est
conservée si celle-ci reste affichée, effacée sinon.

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

Une adresse du répertoire est toujours joignable : le séquenceur cherche d'abord la porte dans
le répertoire, puis dans le réseau par défaut. Une adresse absente des deux mène à l'échec du
dernier chevron.
