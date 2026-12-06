# Pygame Hangman

Graphical Hangman exercise with difficulty selection, hints and round resets.

**Türkçe:** Zorluk seçimi, ipucu ve tekrar oynama akışı içeren Pygame kelime tahmin oyunu.

## Technology

Python · Pygame

## What it demonstrates

- Select a difficulty and guess letters.
- Draw game state and show feedback.
- Offer hints and reset a round.

## Getting started

Run from the repository root with Python 3.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux: source .venv/bin/activate
python -m pip install pygame
python Hangman.py
```

Before launch, supply the seven referenced stage images, `hangman0.png` through `hangman6.png`, in the working directory.

## Code map

- [`Hangman.py`](<Hangman.py>): game loop, rendering and difficulty flow

## Current scope

The referenced stage images are missing from this repository, so a fresh clone cannot launch successfully until those assets are provided.
