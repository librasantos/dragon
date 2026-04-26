# Dragon Slayer 🐉⚔️

A side-scrolling dragon-slaying adventure built for kids. Tap-to-move controls, 5 boss levels with unique biomes, swappable weapons (axe, hammer, bow), and a wave-based zombie graveyard level.

## Levels

1. **Fire Dragon** — Lava biome, classic boss fight (8 hits)
2. **Ice Dragon** — Frozen tundra with frost breath, falling icicles, slippery ground (12 hits)
3. **Zombie King** — Graveyard with wave-based combat, defeat 12 zombies to summon the King boss
4. **Shadow Dragon** — (20 hits)
5. **King Dragon** — Final boss (30 hits)

## Controls

- **Joystick (bottom-left)** — Move Steve left/right
- **JUMP (blue)** — Jump (double-jump supported)
- **FIGHT (red)** — Swing the current weapon
- **SWAP (yellow)** — Cycle between Axe, Hammer, Bow

## Tech

Single-file HTML game using [Phaser 3.80.1](https://phaser.io). No build step, no dependencies beyond the Phaser CDN.

## Deploy

### Vercel
Drop this folder into Vercel — it auto-detects as a static site. Or:
```bash
vercel --prod
```

### GitHub Pages
Push to a GitHub repo, then in repo Settings → Pages, set source to `main` branch root. The game will be live at `https://YOUR-USERNAME.github.io/dragon-slayer/`.

### Local
Open `index.html` directly in a browser, or serve with any static server:
```bash
python3 -m http.server 8000
```
