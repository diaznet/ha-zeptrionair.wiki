**English** · [Deutsch](de-Lichter-und-Dimmer) · [Français](fr-Lumieres-et-variateurs) · [Italiano](it-Luci-e-dimmer) <!-- languages -->

# Lights and dimmers

## On/off lights

Each on/off channel is a light entity. Switching it in Home Assistant or at the wall updates the state within a fraction of a second.

## Dimmers

> **Experimental:** dimmers haven't been tested on real hardware yet. Feedback from dimmer owners is welcome: please [open an issue](https://github.com/diaznet/ha-zeptrionair/issues).

Dimmer channels are lights with a brightness. The zApp has no "set brightness" command and reports a dimmer only as *on* or *off*, whatever its brightness. So the integration works like this:

- **Brightness is tracked by Home Assistant.** It remembers the brightness it set, also across restarts.
- **A requested brightness is reached by dimming for a computed time:** from the known brightness when the light is on, or by switching on (100 %) and dimming down when it is off.
- **Changes made at the wall** are seen as on/off only. After dimming at the wall, the shown brightness is the last one set in Home Assistant.

The computed time comes from the *Full dimming time* setting: the milliseconds a dimmer needs from 0 % to 100 % (default 5500). If brightnesses come out too bright or too dark, adjust it in the [options](Options#dimmers).

## Scenes and names

Lights have 4 scenes like covers. See [Scenes](Scenes). Their names can be written to the zApp with [`zeptrionair.write_name`](Actions#write-name).
