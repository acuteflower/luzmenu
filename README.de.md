<p align="center"><img src="docs/brand/hero.png" alt="Luz" width="100%"></p>

<p align="center">[Luz](https://github.com/acuteflower/luz) · **LuzMenu** · [LuzHook](https://github.com/acuteflower/luzhook) &nbsp;·&nbsp; <a href="https://acuteflower.github.io/luzmenu/de.html">Webseite</a> &nbsp;·&nbsp; <a href="https://github.com/acuteflower/luz/releases">Herunterladen</a> &nbsp;·&nbsp; <a href="README.md">English</a></p>

# Stell deine Figur und deine Fahrt ein.

F2 öffnet Regler, die den Wert des Spiels neben deinem zeigen: Gesundheit, Ausdauer, Laufen, Springen, Fahndung. Schließt du es, bleibt das HUD: Tacho, Koordinaten, Bildrate, Fahndungs-Timer, angeheftete Werte.

> **1.0.0 · im Test** &nbsp; Der erste Release wird gerade im Spiel getestet. Rückmeldungen sind willkommen. Nur für den Offline-Storymodus. Nichts davon berührt das Online-Spiel.

> Teil von [Luz](https://github.com/acuteflower/luz): dort gibt es das ganze Paket, LuzHook, Luz und LuzMenu in einem Download.

## Ein Blick hinein

<table><tr><td width="25%" valign="top"><a href="docs/brand/de-player.jpg"><img src="docs/brand/de-player.jpg" alt="Spieler"></a><br><sub><b>Spieler</b><br>Regler für Gesundheit, Ausdauer und mehr; 5 heftet einen Wert an, das Spiel ändert ihn dann nicht.</sub></td><td width="25%" valign="top"><a href="docs/brand/de-hud.jpg"><img src="docs/brand/de-hud.jpg" alt="HUD"></a><br><sub><b>HUD</b><br>Sechs Anzeigen am Straßenrand, jede einzeln einschaltbar.</sub></td><td width="25%" valign="top"><a href="docs/brand/de-settings.jpg"><img src="docs/brand/de-settings.jpg" alt="HUD-Einstellungen"></a><br><sub><b>HUD-Einstellungen</b><br>Rundtacho oder Ziffern, km/h oder mph, Position und Größe.</sub></td><td width="25%" valign="top"><a href="docs/brand/de-wanted.jpg"><img src="docs/brand/de-wanted.jpg" alt="Fahndung"></a><br><sub><b>Fahndung</b><br>Setzen, begrenzen und wählen, wie schnell die Polizei dich bemerkt.</sub></td></tr></table>

<sub>Vorschauen: die echten Menüs, mit ihrem eigenen Renderer über Screenshots aus dem Spiel gezeichnet.</sub>

<p align="center"><img src="docs/brand/live-hud.jpg" alt="HUD in game" width="100%"><br><sub>Echter Screenshot aus dem Spiel: Tacho und Bildrate des HUD während der Fahrt.</sub></p>

## Was es kann

- **Zustand** · Gesundheit und ihr Maximum (50 bis 500 %), Selbstheilung (x0 bis x20), Ausdauer und wie schnell sie sinkt, alles auffüllen, sauber machen (Blut, Schmutz, Nässe).
- **Schutz** · Unverwundbar, Hinfallen an oder aus.
- **Bewegung** · Laufgeschwindigkeit x0,5 bis x5, Sprunghöhe x1 bis x10, Gleiten im Fall, Schwimmen x1 bis x5.
- **Fahndung** · Fahndungsstufe, die höchste mögliche, wie schnell du gesucht wirst, wer dich ignoriert, wie sichtbar du bist.
- **Geld** · Dein Bargeld, +250.000 $.
- **HUD** · Tacho (rund oder Ziffern, km/h oder mph, Strecke), Gesundheit und Ausdauer, Koordinaten und Richtung, Bildrate mit Verlauf, Fahndungs-Timer, angeheftete Werte. Alle sechs sind anfangs aus; Position und Größe bestimmst du.

## Tasten

| | |
|---|---|
| <kbd>F2</kbd> | LuzMenu: Trainer öffnen und schließen |
| <kbd>7 / 9</kbd> | Im Menü: Reiter davor / danach (Nummernblock) |
| <kbd>8 / 2</kbd> | Im Menü: hoch / runter |
| <kbd>4 / 6</kbd> | Markierten Wert ändern (gehalten: schneller) |
| <kbd>5</kbd> | Umschalten oder Livewert anheften |
| <kbd>Entf</kbd> | Zurück zum Wert des Spiels |

## HUD-Vorlagen

Drei fertige HUD-Zusammenstellungen in [examples](examples/README.md): Fahren, Erkunden, Minimal.

## Installieren

LuzMenu ist im Luz-Paket: [Download und Anleitung](https://github.com/acuteflower/luz#installieren).

## Mitmachen

Beiträge sind willkommen: [Leitfaden](CONTRIBUTING.md) · [Fehler melden](https://github.com/acuteflower/luzmenu/issues/new/choose). Code gehört nach [LuzHook](https://github.com/acuteflower/luzhook), dort entstehen alle drei Teile.

---

<sub>[MIT](LICENSE) · [Hinweise zu Dritten](https://github.com/acuteflower/luzhook/blob/main/NOTICE.md) · Unabhängiges Fanprojekt für den Offline-Storymodus. Keine Verbindung zu Rockstar Games oder Take-Two Interactive. Die Screenshots zeigen das Spiel; Menüs, Logo und Code gehören zum Projekt.</sub>
