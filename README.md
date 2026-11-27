# Singing Bowls 1.5

A calm, offline singing bowl app for Windows. Browse 14 bowls with `<` and `>`, strike them, or stir them yourself: draw circles around a bowl with your finger or mouse and it starts to sing. Every sound is synthesized live with the Web Audio API, so there are no audio files and the app needs no internet.

![Singing Bowls](logo.png)

## Phone or tablet?

One app for phones and tablets: the same APK installs on both and adapts to the screen by itself.

- **Phone:** one bowl at a time, swipe with ‹ ›; the *Phone speaker* mode switches on by itself so the deep bowls don't buzz.
- **Tablet:** the same app with a bigger bowl, easier for drawing circles; the phone-speaker mode is off.


## What's new in 1.5

- **Clean sound on Android:** some Android phones crackled because the WebView ran out of audio buffer. On Android the app now uses a larger audio buffer, a shorter reverb tail and schedules notes 20 ms ahead. Desktop is unchanged.

## Bowls

| # | Bowl | Note | Theme |
|---|------|------|-------|
| 1 | Jambati bowl (the giant) | G2 | Earth |
| 2 | Large Tibetan bowl | C3 | Root |
| 3 | Om bowl (136.1 Hz) | C♯3 | Om |
| 4–9 | Tibetan bowls | D3 – B3 | Sacral, Solar plexus, Heart, Throat, Third eye, Crown |
| 10 | Mani bowl (small, Nepalese) | A4 | Clarity |
| 11 | Crystal bowl | C4 | Quartz |
| 12 | Rose quartz bowl | A3 (A = 432 Hz) | 432 Hz |
| 13 | Japanese keisu | F♯3 | Zen |
| 14 | Japanese rin | E5 | Temple bell |

## Controls

| Key | Action |
|-----|--------|
| `<` `>` / `,` `.` / `←` `→` | Previous / next bowl |
| `1`–`14` | Jump to a bowl (type two digits quickly for 10–14) |
| `Space` or tap the bowl | Strike (tap near the rim for a brighter tone) |
| Draw circles around the bowl | Stir it yourself: about one round per second makes it sing fully, stop moving and it fades |
| `W` | Let the bowl sing by itself |
| `S` | Silence |

Volume and reverb sliders are at the bottom of the window. The app remembers your settings.

## Languages

English (default) and Dutch, plus German, French and Spanish. Pick another language in the menu at the top right. On first start the app uses your system language if it's available.

## Install (Windows)

1. Download this repository (**Code → Download ZIP**) and unzip it.
2. Double-click `launch.vbs`. The app opens in its own Microsoft Edge window.

You can also open `index.html` in any modern browser.

To get a desktop shortcut: right-click `launch.vbs` → **Send to → Desktop (create shortcut)**, then set `icon.ico` as the icon in the shortcut's properties.

## Support

If you enjoy the bowls, you can [buy me a coffee ☕](https://urbantechmonk.gumroad.com/coffee).

---

## Nederlands

Een rustige klankschalen-app voor Windows die zonder internet werkt. Met `<` en `>` blader je door 14 schalen. Je kunt ze aanslaan of laten zingen. Je kunt ze ook zelf laten zingen door er met je vinger of muis cirkels omheen te trekken. Alle klanken worden live opgewekt. Start de app door te dubbelklikken op `launch.vbs`. De taal kies je rechtsboven.

## License

MIT, see [LICENSE](LICENSE).
