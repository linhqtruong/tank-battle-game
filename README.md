# Tank Battle Game

Arena tank combat in destructible arenas against smart enemy AI.

**▶ Play the live demo: [linhtruong.com/game/tank](https://linhtruong.com/game/tank)** — no install, runs in your browser.
You can also open `Tank Battle.html` from this repo locally, or use this repo's GitHub Pages site once enabled.

![Gameplay](gameplay.gif)

**Controls:** WASD / arrow keys to drive, Space to fire — mouse aim and touch supported.

## The AI in this game

Enemy tanks are arena-aware agents that path, aim and take cover; the demo mode pits the same agent against them. Every game in this series ships with an **AI attract mode** (idle on the menu and the game demos itself) and a **toggleable Auto-AI** that can take over play at any time.

## Architecture

```mermaid
flowchart LR
    IN[Input<br/>keys · mouse aim · touch] --> PLAYER[Player tank]
    ARENA[Arena<br/>destructible cover] --> ENT[Entities<br/>tanks · shells · effects]
    PLAYER --> ENT
    EAI[Enemy agents<br/>pathing · aim · cover] --> ENT
    ENT --> COL[Collision & damage]
    COL --> REN[Render<br/>arena canvas]
    DEMO[Demo agent<br/>same brain, player side] -->|demo input| PLAYER
    COL --> SAVE[(localStorage<br/>best score)]
```

The whole game — engine, AI, graphics, sound — lives in the single file `Tank Battle.html`: a strict-mode IIFE with banner-sectioned modules (input, loop, entities, AI, render, audio), so the file that ships is the file you read.

## Engineering rules

- **One self-contained HTML file** — no build step, no dependencies, no frameworks. View source; that's the whole project.
- **Zero external requests** — graphics are procedural canvas, sound is synthesized WebAudio, and any fonts are embedded in the file. Disconnect the network and it still runs perfectly.
- **Deliberate dialect** — the JavaScript sticks to a widely compatible style (strict-mode IIFE, `var`, function declarations) so the exact file that ships runs on any modern or modest browser, straight off disk, with no transpile step.
- **Desktop + mobile** — keyboard/mouse and touch controls, responsive fullscreen layout.
- **Persistent records** — best scores and settings in `localStorage`.

## Testing

Headless smoke tests ship in `tests/` (Node 18+, zero dependencies):

```sh
node tests/smoke.mjs
```

They verify zero external requests, the single-file shape, a clean parse, and 30 animation frames of runtime without throwing.

## Run locally

```sh
git clone https://github.com/linhqtruong/tank-battle-game.git
cd tank-battle-game
# open index.html (redirects to the game) — or open Tank Battle.html directly
```

## Author

Built by [Linh Q Truong](https://github.com/linhqtruong) — Senior AI Engineer. One of eight single-file AI arcade games, all playable at [linhtruong.com/games](https://linhtruong.com/games/).

**Website: [LinhTruong.com](https://linhtruong.com)**

## License

MIT — see [LICENSE](LICENSE).
