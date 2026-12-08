# Compilation

## Prérequis

- CMake ≥ 3.24
- Compilateur C++20 (GCC ≥ 11, Clang ≥ 14, MSVC 2022)
- Sous Linux, les bibliothèques de développement du fenêtrage :
  `libx11-dev libxrandr-dev libxcursor-dev libxi-dev libudev-dev libgl1-mesa-dev`

SFML 3.1.0 est récupérée automatiquement via `FetchContent`, ainsi que ses dépendances
(FreeType, HarfBuzz, Vorbis, FLAC…) grâce à l'option `SFML_USE_SYSTEM_DEPS=OFF` :
aucun paquet SFML système n'est nécessaire. La première configuration prend donc
quelques minutes.

## Construction

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/stargate-command
```

Le dossier `assets/` est copié à côté de l'exécutable après chaque compilation.
Au démarrage, les ressources sont cherchées dans cet ordre :

1. `<dossier de l'exécutable>/assets`
2. `<dossier courant>/assets`
3. le dossier `assets/` des sources (chemin fixé à la compilation)
