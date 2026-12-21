# dchaitu.github.io

The GitHub Pages site for this account. It hosts the web build of **Ants vs Bees**, a tower-defence game written in Flutter.

**Live site:** https://dchaitu.github.io

## About the game

You place different kinds of ants (harvester, thrower, wall, ninja, scuba, queen and more) in a tunnel. Each ant costs food and attacks at a different range. You win if the ants destroy every bee, and you lose if a bee reaches the start of the tunnel.

## What's in this repo

This repo holds only the compiled output of `flutter build web` (`index.html`, `main.dart.js`, CanvasKit and the game's images and GIFs). The Dart source code is in [unit_test_game](https://github.com/dchaitu/unit_test_game).

## Updating the site

```bash
# in the unit_test_game repo
flutter build web --release
# copy the contents of build/web into this repo, then commit and push
```

## Tech stack

Flutter (web), Dart, GitHub Pages
