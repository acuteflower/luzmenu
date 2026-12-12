![LuzMenu · Trainer & HUD](docs/brand/hero.png)

<div align="center">

[Luz](https://github.com/acuteflower/luz) · **LuzMenu** · [LuzHook](https://github.com/acuteflower/luzhook)

[Interactive preview](https://acuteflower.github.io/luzmenu/) &nbsp; · &nbsp; [Releases](https://github.com/acuteflower/luzmenu/releases) &nbsp; · &nbsp; [Contribute](CONTRIBUTING.md) &nbsp; · &nbsp; [Deutsch](README.de.md)

</div>

# LuzMenu · Trainer & HUD

Press F2 to tune player settings and choose the information you want to keep on screen. Close the menu and the HUD takes over.

> **v1.0.0 · In testing** &nbsp; The first release is in preparation. In-game verification is pending. Offline story mode only.

## Preview

<table>
<tr><th>A dial that travels with you</th><th>Choose what stays visible</th><th>Adjust a live value</th></tr>
<tr><td width="33%"><a href="docs/brand/en-hud.png"><img alt="A dial that travels with you" src="docs/brand/en-hud.png" width="100%"></a></td><td width="33%"><a href="docs/brand/en-settings.png"><img alt="Choose what stays visible" src="docs/brand/en-settings.png" width="100%"></a></td><td width="33%"><a href="docs/brand/en-player.png"><img alt="Adjust a live value" src="docs/brand/en-player.png" width="100%"></a></td></tr>
</table>

_Rendered with sample data and original artwork. Select the image for full size._

- **A dial that travels with you** · Switch between the circular dial and compact digits. Choose km/h or mph, watch the trip distance or hide the speedometer on foot.
- **Choose what stays visible** · Turn on a compass with XYZ coordinates, a frame rate graph, chase duration, health and stamina, or pinned values. All six displays start off.
- **Adjust a live value** · Use the arrows for small steps or enter a number. On supported rows, pin a value with Enter or restore the game setting with Delete.

## Quick start

LuzHook builds the complete package for Windows x64. Keep the three components together. This repository hosts the HUD guide, example presets and issue tracker.

[Build instructions](https://github.com/acuteflower/luzhook#building) · [Installation](https://github.com/acuteflower/luzhook#install) · [HUD presets](examples/README.md) · [Source](https://github.com/acuteflower/luzhook/tree/main/luz/src/menu)

| Key | Action |
| --- | --- |
| <kbd>F2</kbd> | Open or close LuzMenu |
| <kbd>7 / 9</kbd> | Change tabs on the number pad |
| <kbd>4 / 6</kbd> | Adjust the selected value |
| <kbd>5</kbd> | Toggle or pin on supported rows |

## Pull requests welcome

Send a HUD layout fix, a controller improvement or a screenshot showing where a label clips. [Open an issue](https://github.com/acuteflower/luzmenu/issues/new/choose) · [Contribution guide](CONTRIBUTING.md)



---

[MIT](LICENSE) · [Third-party notices](https://github.com/acuteflower/luzhook/blob/main/NOTICE.md) · Independent fan project for offline story mode. Unaffiliated with Rockstar Games or Take-Two Interactive.
