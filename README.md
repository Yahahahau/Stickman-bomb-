# Stickman Bomb

A 2D side-scrolling hot-potato bomb game. Run, jump and shove across wide maps with up to 100 AI stickmen. Pass the lit bomb by touching someone before the fuse runs out. Last one standing wins.

Single-file HTML5 canvas game (`index.html`) plus sound files in `snd/`. No build step, no dependencies, no backend.

**Play:** https://yahahahau.github.io/stickman-bomb-/

## Features

- 4 map layouts (islands, towers, hills, scaffold), 8 to 100 players, AI personalities (Ace, Clown, Scaredy, Dummy, Sheep)
- Push ability with per-character cooldowns, ice blocks with physics, flying heads, events (pile-up, low gravity, panic, bomb rain)
- Full round **replay** (deterministic re-simulation): timeline, explosion markers, speed, 4 camera modes, zoom and pan, fullscreen
- Meme scream sound effects on funny moments
- Verlet ragdolls when pushed or blasted (bots and player), ragdoll corpses, big explosion effects, color splatter in each stickman's own color (can be turned off in Settings)
- **Quick mode** (about 1.5 minutes, sudden death at 70 s) or **Full round**, with instant Play Again
- **Hat locker**: 20 hats, unlocked by total score; best score per mode (saved in the browser)
- **Pause** (Esc / P / pause button) and **Settings**: volume, meme screams, screen shake, tutorial tips, touch button size
- Tutorial tips during the first 3 rounds
- Touch controls on phones and tablets, keyboard on desktop

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys / A D | left / right buttons |
| Jump (double jump) | Up / W / Space | jump button |
| Dash | Shift / K | lightning button |
| Push | E / F / J | hand button |
| Zoom | + / - / mouse wheel | pinch, or zoom buttons |
| Pause | Esc / P | pause button |
| Play again (game over) | Enter / R | Play Again button |

## Embedding (Rezona / iframe / WebView)

The game fits whatever size its frame has, in any aspect ratio (tall, wide, short or narrow). It listens to `resize`, `orientationchange`, `visualViewport` and `ResizeObserver`, and also re-checks the size every few frames for WebViews that never send resize events. A collapsed or hidden frame is ignored until it has a real size again. On small frames the menus, HUD, touch buttons and replay bar scale down automatically.

Progress and settings are stored in `localStorage` (keys starting with `sb_`); if storage is blocked the game still runs, it just doesn't remember. The game also auto-pauses when the page is hidden.

It needs no popups, no parent page access and no Fullscreen API (the replay "full screen" button falls back to hiding all UI when the host blocks fullscreen). Audio starts after the first tap, and pauses when the page is hidden.

```html
<iframe
  src="https://yahahahau.github.io/stickman-bomb-/"
  style="width:100%;height:100%;border:0"
  allow="autoplay; fullscreen"
  allowfullscreen
  loading="lazy"></iframe>
```

## Deploy

Any static host works. For GitHub Pages: Settings, Pages, deploy from branch `main`, folder `/ (root)`.

## Credits

Icons from [SVG Repo](https://www.svgrepo.com) - Solar Icons (CC BY). Some sound effects come from third-party collections and games; check their licenses before publishing commercially.
