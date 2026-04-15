# SHADOW OPS: INFILTRATION

A top-down 2D stealth game built entirely in a single HTML file with canvas rendering.

## Play

Open `index.html` in any modern browser. No server required.

## Controls

| Key | Action |
|-----|--------|
| WASD / Arrow Keys | Move |
| Shift | Sprint (uses stamina) |
| Escape | Abort mission |

## Features

- **10 levels** with increasing difficulty
- **Raycasted vision cones** — enemy vision stops at walls
- **5 upgrades**: Agility, Shadow, Endurance, Intuition, Resilience
- **Save system** — progress persists via localStorage
- **Procedural audio** — Web Audio API sound effects
- **Dark military theme** with neon accents

## Upgrades

| Upgrade | Tiers | Effect |
|---------|-------|--------|
| Agility | 5 | +10% move speed per tier |
| Shadow | 5 | -8% enemy vision range per tier |
| Endurance | 3 | +1s sprint duration per tier |
| Intuition | 3 | Show enemy patrol paths |
| Resilience | 3 | +0.5s grace period on detection |

## Credits

Earned by completing missions. Bonuses for par time and no-alert runs.