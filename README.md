# Rotorwash: Campaigns

A low-poly helicopter combat game that runs in the browser, in the spirit of Desert Strike.
Three campaigns (Vietnam, Gulf War 1991, Ukraine 2022–2024), 22 helicopters in three tiers, tiered weapons.

**Play:** open `index.html` in a browser, or visit the GitHub Pages address of this repository.

## Controls

| Action | Keyboard / mouse | Controller |
|---|---|---|
| Fly | W A S D | Left stick |
| Aim | Mouse | Right stick (with gentle aim assist) |
| Guns | Left click | RT / RB |
| Rockets and missiles | Right click | LT / LB |
| Land / take off | Space | A |
| High / low | C | B |
| Flares | F | X |
| Reload (Cobra: turret mode) | R (T) | Y |
| Switch weapon | 1 2 3 | D-pad left / right |
| Map | Tab | View / Back |
| Pause | Esc | Start |

In menus, use the D-pad or left stick to move, A to choose and B to go back.

## Publishing with GitHub Pages

1. Create a new repository on GitHub and upload all files from this folder (including the hidden `.github` folder and `.nojekyll`).
2. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The included workflow publishes the game on every push to `main`. The address appears under Settings → Pages,
   usually `https://<your-user-name>.github.io/<repository-name>/`.

The game is a single HTML file and loads three.js from a CDN, so it needs an internet connection the first time.
Progress is saved in the browser.
