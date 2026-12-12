<p align="center"><img src="docs/brand/hero.png" alt="Luz" width="100%"></p>

<p align="center">[Luz](https://github.com/acuteflower/luz) · **LuzMenu** · [LuzHook](https://github.com/acuteflower/luzhook) &nbsp;·&nbsp; <a href="https://acuteflower.github.io/luzmenu/">Website</a> &nbsp;·&nbsp; <a href="https://github.com/acuteflower/luz/releases">Download</a> &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a></p>

# Set up your character and your drive.

Press F2 for sliders that show the game's value next to yours: health, stamina, running, jumping, wanted level. Close it and the HUD stays: speedometer, coordinates, frame rate, chase timer, pinned values.

> **1.0.0 · in testing** &nbsp; The first release is being tested in game. Feedback is welcome. Offline story mode only. Nothing here touches online play.

> Part of [Luz](https://github.com/acuteflower/luz): get the whole package there, LuzHook, Luz and LuzMenu in one download.

## Look inside

<table><tr><td width="25%" valign="top"><a href="docs/brand/en-player.jpg"><img src="docs/brand/en-player.jpg" alt="Player"></a><br><sub><b>Player</b><br>Sliders for health, stamina and more; 5 pins a value so the game can&#x27;t change it.</sub></td><td width="25%" valign="top"><a href="docs/brand/en-hud.jpg"><img src="docs/brand/en-hud.jpg" alt="HUD"></a><br><sub><b>HUD</b><br>Six displays beside the road, each switched on by itself.</sub></td><td width="25%" valign="top"><a href="docs/brand/en-settings.jpg"><img src="docs/brand/en-settings.jpg" alt="HUD settings"></a><br><sub><b>HUD settings</b><br>Dial or digits, km/h or mph, where and how big.</sub></td><td width="25%" valign="top"><a href="docs/brand/en-wanted.jpg"><img src="docs/brand/en-wanted.jpg" alt="Wanted level"></a><br><sub><b>Wanted level</b><br>Set it, cap it, and choose how fast the police notice you.</sub></td></tr></table>

<sub>Previews: the real menus, drawn by their own renderer over in-game screenshots.</sub>

<p align="center"><img src="docs/brand/live-hud.jpg" alt="HUD in game" width="100%"><br><sub>Real in-game screenshot: the HUD's speedometer and frame rate while driving.</sub></p>

## What it does

- **Condition** · Health and its maximum (50 to 500 %), healing by itself (x0 to x20), stamina and how fast it drains, fill up, clean up (blood, dirt, wetness).
- **Protection** · Invincible, falling over or not.
- **Movement** · Running speed x0.5 to x5, jump height x1 to x10, gliding when falling, swimming speed x1 to x5.
- **Wanted** · Wanted level, the highest it can go, how fast you are wanted, who ignores you, how visible you are.
- **Money** · Your cash, +$250,000.
- **HUD** · Speedometer (dial or digits, km/h or mph, trip), health and stamina, coordinates and heading, frame rate with history, chase timer, pinned values. All six start off; position and size are yours.

## Keys

| | |
|---|---|
| <kbd>F2</kbd> | LuzMenu: open and close the trainer |
| <kbd>7 / 9</kbd> | In a menu: the tab before / after (number pad) |
| <kbd>8 / 2</kbd> | In a menu: up / down |
| <kbd>4 / 6</kbd> | Change the selected value (held: faster) |
| <kbd>5</kbd> | Switch, or pin a live value |
| <kbd>Del</kbd> | Back to the game's value |

## HUD presets

Three ready HUD setups in [examples](examples/README.md): drive, explore, minimal.

## Install

LuzMenu comes in the Luz package: [download and guide](https://github.com/acuteflower/luz#install).

## Contribute

Pull requests welcome: [guide](CONTRIBUTING.md) · [Report a problem](https://github.com/acuteflower/luzmenu/issues/new/choose). Code lives in [LuzHook](https://github.com/acuteflower/luzhook), where all three parts are built.

---

<sub>[MIT](LICENSE) · [Third-party notices](https://github.com/acuteflower/luzhook/blob/main/NOTICE.md) · Independent fan project for offline story mode. Not affiliated with Rockstar Games or Take-Two Interactive. Screenshots show the game; the menus, logo and code are the project's own.</sub>
