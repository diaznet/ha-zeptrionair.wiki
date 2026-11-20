<!-- languages --> **English** · [Deutsch](de-Fehlerbehebung) · [Français](fr-Depannage) · [Italiano](it-Risoluzione-dei-problemi)

# Troubleshooting

## A zApp isn't discovered

- Discovery uses mDNS, which doesn't always cross Wi-Fi networks, VLANs or guest networks. Add the zApp manually by its IP address (see [Setup](Setup#adding-a-zapp)).
- Find the IP address in your router's list of clients; zApps are usually named `zapp-` followed by their serial number.
- Give each zApp a fixed IP address (DHCP reservation).

## *Could not connect to a zeptrionAir device at this address*

- Check that Home Assistant and the zApp are on the same network, or that your firewall allows HTTP (port 80) from Home Assistant to the zApp.
- Open `http://<address>/zrap/id` in a browser on the same network: a zApp answers with a short XML document.
- If the zApp doesn't answer at all, cut its power briefly (the circuit breaker). It can't be restarted remotely.

## Entities are unavailable

The integration keeps a live connection to each zApp. When it drops, entities stay available for **60 seconds** and recover by themselves when the zApp is back. They become unavailable only after a longer outage.

- Check the zApp's Wi-Fi signal (the *Wi-Fi signal* sensor, see below) and the *Short outages* / *Long outages* counters.
- Press **Reconnect** (see below).
- If the zApp's address changed, see [Changing the address](Setup#changing-the-address).

## Reconnect

The **Reconnect** button on the zApp device reloads that zApp in Home Assistant: new connection, fresh states, same entities. It stays usable while the zApp is unavailable. It doesn't restart the zApp itself.

## Diagnostic sensors

These sensors are disabled by default; enable them on the zApp device page (see [Setup](Setup#devices-and-entities)).

| Sensor | Meaning |
|---|---|
| *Wi-Fi signal* | signal strength in dBm |
| *Device temperature* | temperature inside the zApp |
| *Connections* | how often the live connection was established since the zApp was loaded (Home Assistant start, reload or *Reconnect*) |
| *Short outages* | connection drops that recovered within 60 s (entities stayed available) |
| *Long outages* | connection drops that lasted longer |

Many short outages point to a weak Wi-Fi signal.

## Covers

| Symptom | Cause and fix |
|---|---|
| State *unknown* | The direction of a run couldn't be determined (e.g. a scene or a Smartbutton on another zApp, while the cover wasn't at an end stop). Open or close the cover fully once. |
| No position, *set position* missing | Position estimation is off. [Calibrate](Covers#1-calibrate-recommended) the cover. |
| *The current position is unknown* | Open or close the cover fully once, then set the position again. |
| Position drifts | Calibrate again. Every full run to an end stop corrects the position. |
| *…: the sequence was interrupted. Nothing was changed.* | The cover was stopped or reversed during calibration, or it didn't start. Start again and leave it alone for three full runs. |
| *… is already running a calibration or scene sequence* | Wait for the running calibration or scene storing to finish. |

## Dimmers

Brightness too high or too low: adjust *Full dimming time* (see [Options](Options#dimmers)). Brightness changed at the wall isn't seen (see [Lights and dimmers](Lights-and-dimmers#dimmers)).

## Debug logging

Add this to `configuration.yaml` and restart, or enable debug logging from the integration page (**⋮ → Enable debug logging**):

```yaml
logger:
  logs:
    custom_components.zeptrionair: debug
    zeptrionair_api: debug
```

## Testing a zApp without Home Assistant

The [zeptrionair-api](https://github.com/diaznet/zeptrionair-api) library has a command-line tool:

```bash
pip install "zeptrionair-api[cli]"
zeptrion info 192.168.1.50    # device, channels, front
zeptrion watch 192.168.1.50   # live key presses and channel changes
```

## Report a problem

[Open an issue](https://github.com/diaznet/ha-zeptrionair/issues) with:

1. your Home Assistant and integration versions;
2. a **diagnostics download**: zApp device page → **⋮ → Download diagnostics**. Host, serial, MAC address, names and groups are removed from it;
3. a debug log of the problem, if possible.
