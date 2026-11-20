<!-- languages --> **English** · [Deutsch](de-Startseite) · [Français](fr-Accueil) · [Italiano](it-Home)

# Feller zeptrionAir for Home Assistant

A custom integration for **Feller zeptrionAir** Wi-Fi switches (zApp 3340-2-x and 3340-4-x). It is fully local: no cloud, no account. Wall-switch presses show up in Home Assistant within a fraction of a second, because the zApp pushes every change.

**What you get:**
- **Lights:** on/off channels, and dimmers (experimental).
- **Covers:** blinds, shades and awnings. *Open/closed* is detected from the end stops without any setup. The position is estimated from travel times, which the integration measures for you. Blinds get slat controls.
- **Scenes:** recall and store the 4 scenes of each channel. Scenes recalled on the wall are followed.
- **Keys:** an event for every Smartfront key and Smartbutton, for your automations.
- **Smartbuttons:** program them from Home Assistant. They then work without Home Assistant.
- **Smartfront LEDs:** use the LED behind each key as a small status light.

## Documentation

| Page | Read it to… |
|---|---|
| [Installation](Installation) | install, update or remove the integration |
| [Setup](Setup) | add your zApps and understand the devices and entities you get |
| [Lights and dimmers](Lights-and-dimmers) | control on/off lights and dimmers |
| [Covers](Covers) | get open/closed and positions for blinds, shades and awnings |
| [Slats](Slats) | turn the slats of a blind |
| [Scenes](Scenes) | store and recall the scenes kept on the zApp |
| [Keys, events and LEDs](Keys-events-and-LEDs) | react to key presses and use the Smartfront LEDs |
| [Smartbuttons](Smartbuttons) | program a Smartbutton from Home Assistant |
| [Actions](Actions) | look up every action and its fields |
| [Automation examples](Automation-examples) | copy ready-made automations |
| [Options](Options) | look up every setting and its default |
| [Troubleshooting](Troubleshooting) | fix discovery, connection or cover problems |
| [FAQ](FAQ) | find quick answers |

## Supported hardware

| Hardware | Status |
|---|---|
| 3340-2-B, firmware 01.08.28: on/off lights, blinds and shades, Smartfront | tested on real devices |
| 3340-2-A, 3340-4-A/B, dimmers, awnings, sensor fronts, firmware before 01.08 | expected to work, **untested** |

Have untested hardware? Please [open an issue](https://github.com/diaznet/ha-zeptrionair/issues) and attach a diagnostics download (see [Troubleshooting](Troubleshooting#report-a-problem)).

Requires Home Assistant **2025.2** or newer. Not affiliated with or endorsed by Feller AG.
