<!-- languages --> **English** · [Deutsch](de-Optionen) · [Français](fr-Options) · [Italiano](it-Opzioni)

# Options

Covers and dimmers have settings per channel: **Settings → Devices & services → Feller zeptrionAir → Configure** on the zApp's entry, then choose the channel. Changes apply immediately, without reloading.

On/off lights have no settings. A zApp without covers or dimmers answers *This device has no covers or dimmers to configure.*

## Covers

| Setting | Default | Range | Meaning |
|---|---|---|---|
| **Estimate position** | off, on once both times are measured | on/off | show an estimated position and allow *set position*. See [Covers](Covers#position-estimation) |
| **Learn travel times** | on | on/off | measure the travel times from full runs between the end stops that nobody stopped |
| **Travel time up** | 30 s | 1–300 s | seconds from fully closed to fully open |
| **Travel time down** | 30 s | 1–300 s | seconds from fully open to fully closed |
| **Slat tilt time** | 0 s (no slats) | 0–10 s | seconds the slats of a blind need to turn fully. See [Slats](Slats) |
| **Step duration** | 250 ms | 100–32000 ms | how long *Step up* / *Step down* and `move_step` move the cover |

**How the settings interact:**
- *Calibrate* and *Learn travel times* write the measured times into *Travel time up/down*. You see them the next time you open the settings.
- *Calibrate* always switches *Estimate position* on.
- Learning switches estimation on only if you haven't saved the settings with *Estimate position* off. If you did, switch it on yourself.
- With *Learn travel times* on, a time you typed in is replaced by the next measured one. Switch learning off to keep your own times.

## Dimmers

| Setting | Default | Range | Meaning |
|---|---|---|---|
| **Full dimming time** | 3400 ms | 500–32000 ms | milliseconds to dim from 0 % to 100 %, used to reach a requested brightness. See [Lights and dimmers](Lights-and-dimmers#dimmers) |
