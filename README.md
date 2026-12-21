# Games By Coder Mohammed

A browser-based HTML5 games portal created by **Mohammed** (`3mora` / `@a.m.i00`), designed with a calm blue-and-dark layout and right-to-left (RTL) Arabic support alongside multi-language switching.

## Included Files

* `index.html`: Self-contained portal featuring the top bar, category sidebar, 16-game grid, theater player view, account/profile modal, ratings, achievements hub, and copyright modal.

* `README.md`: Project overview, setup notes, and deployment instructions.

## Key Features

* **16 Playable Games:** Includes *Snake*, *Laundry Catch*, *Millionaire*, *RPS*, *Tic-Tac-Toe*, *2048*, *Color Match*, and more, with local `localStorage` persistence for high scores and stars (`0/48`).

* **Language & Direction Switching:** Switch between Arabic (`RTL`), English (`LTR`), and additional portal languages from the header selector.

* **Player Profiles & Owner-Only Developer Login:** Players can create and edit their name, bio, and avatar, while developer access is separated behind owner credentials.

* **Modal Background Lock:** Pauses background interaction and active gameplay while modals (login, ratings, achievements, copyright) are open.

* **Developer Links:** [Portal](https://3moragg.github.io/) · [GitHub](https://github.com/3moragg)

## Running & Deployment

1. Open `index.html` directly in a browser, or upload it to your GitHub Pages repository (`3moragg.github.io`).

2. To update the default owner credentials, edit `OWNER_USER` and `OWNER_PASS` in `index.html`. For production security, pair authentication with a backend provider.
