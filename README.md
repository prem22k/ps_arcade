# PS Arcade

Ten small browser games behind one neon lobby. Plain HTML, CSS and JavaScript, with no framework and no build step.

**Play it:** https://ps-arcade.vercel.app

![The PS Arcade lobby](docs/lobby.jpg)

## Games

| Classic | Arcade | Advanced |
|---|---|---|
| Rock Paper Scissors | Tic-Tac-Toe | Snake |
| Guess My Number | Whack-a-Mole | Simon Says |
| Cookie Clicker | | Block Stacker |
| Word Scramble | | Neon Space Dodger |

- Search, filter by category, or let the lobby pick a random game.
- High scores are kept in your browser (`localStorage`). Nothing is sent anywhere.
- The games fit phone screens. Snake and Neon Space Dodger have touch controls.

## Run it locally

The lobby uses JavaScript modules, so it needs a local server:

```bash
git clone https://github.com/prem22k/ps_arcade.git
cd ps_arcade
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Layout

```text
index.html, style.css   the lobby
js/                     search, filters, sound, high scores
games/<name>/           one folder per game
```
