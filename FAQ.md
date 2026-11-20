<!-- languages --> **English** · [Deutsch](de-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ)

# FAQ

## Does it need the cloud or the Feller app?

No. Everything is local, between Home Assistant and the zApps. The Feller zeptrion app keeps working alongside.

## How fast are updates?

A key press or a change of state shows up within a fraction of a second: the zApp pushes every change. As a safety net, the integration also reads the states every 5 minutes (every 30 seconds for zApps without the WebSocket connection).

## Why does my cover show no position?

The zApp reports only *motor running* or *stopped*. The position is estimated from the travel times. Press **Calibrate** once, see [Covers](Covers#position-estimation).

## Why did my blind go up first when I recalled a scene?

That's how the zApp replays cover scenes: it drives to the end stop the scene was stored from, then back. See [Scenes on covers](Scenes#scenes-on-covers).

## Can I move a cover from Home Assistant while someone uses the wall key?

Yes. The last command wins, as with two wall keys. Home Assistant follows what the motor does.

## Can I use the keys for something else in Home Assistant?

Yes, every key and Smartbutton has an event entity. The key keeps doing its job on the zApp. See [Keys, events and LEDs](Keys-events-and-LEDs).

## Does a programmed Smartbutton need Home Assistant?

No. Once programmed, it sends its commands directly to the zApps. See [Smartbuttons](Smartbuttons).

## Why can't Home Assistant read the dimmer brightness?

The zApp reports a dimmer only as on or off. Home Assistant remembers the brightness it set. See [Lights and dimmers](Lights-and-dimmers#dimmers).

## Is my data sent anywhere?

No. The diagnostics download, which you create yourself for a bug report, has host, serial, MAC address and names removed.

## Which zApps are supported?

See [Supported hardware](Home#supported-hardware). Untested hardware is welcome: please report how it works.
