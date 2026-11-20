**English** · [Deutsch](de-Einrichtung) · [Français](fr-Configuration) · [Italiano](it-Configurazione) <!-- languages -->

# Setup

## Adding a zApp

**Automatically:** zApps on your network are discovered (mDNS `_zapp._tcp`, `_http._tcp` for older firmware, and DHCP). They appear under **Settings → Devices & services** as *Discovered*. Click **Add** and confirm.

**Manually:** **Settings → Devices & services → Add integration → Feller zeptrionAir**, then enter the hostname or IP address of the zApp, for example `zapp-12345678` or `192.168.1.50`.

Add each zApp once. Every zApp is its own entry.

> **Tip:** give each zApp a fixed IP address (a DHCP reservation in your router). Discovery doesn't always work across Wi-Fi networks or VLANs, and some zApps answer it poorly.

## Changing the address

When a discovered zApp gets a new IP address, the integration updates it by itself. To change it by hand: **Settings → Devices & services → Feller zeptrionAir**, menu **⋮** of the entry → **Reconfigure**, then enter the new address. The address must belong to the same zApp.

## Devices and entities

Each zApp becomes one **device** (the hub). Each used channel becomes its own device, named after the channel, with the light or cover as its main entity. The room stored on the zApp (its *group*) is suggested as the area.

**Per zApp:**

| Entity | Enabled by default | Page |
|---|---|---|
| *Key N* / *Smartbutton N* events (with a Smartfront) | yes | [Keys, events and LEDs](Keys-events-and-LEDs) |
| *LED N* lights and *Undo LED change* (with a Smartfront) | no | [Keys, events and LEDs](Keys-events-and-LEDs#smartfront-leds) |
| *Reconnect* button | yes | [Troubleshooting](Troubleshooting#reconnect) |
| *Wi-Fi signal*, *Device temperature* | no | [Troubleshooting](Troubleshooting#diagnostic-sensors) |
| *Connections*, *Short outages*, *Long outages* | no | [Troubleshooting](Troubleshooting#diagnostic-sensors) |
| Illuminance, humidity (sensor fronts only, untested) | yes | |

**Per channel:**

| Entity | Enabled by default | Page |
|---|---|---|
| The light or cover | yes | [Lights and dimmers](Lights-and-dimmers), [Covers](Covers) |
| *Recall scene 1–4*, *Store scene 1–4* buttons | no | [Scenes](Scenes) |
| *Step up*, *Step down*, *Calibrate* buttons (covers) | yes | [Covers](Covers) |

To enable an entity that is disabled by default: open the device page, click the hidden entities line (*+N entities not shown*), select the entity, then **⚙ → Enabled**.

## Entity IDs

Home Assistant builds entity IDs from the area and the channel name. A channel "Kitchen Shade" in the area "Kitchen" becomes `cover.kitchen_kitchen_shade`. You can rename any entity ID in its settings. The examples in this wiki use short IDs such as `cover.office_shade`.

## Names on the zApp

The channel names and groups come from the zApp (set with the Feller zeptrion app). To write the names you use in Home Assistant back to the zApp, use the [`zeptrionair.write_name`](Actions#write-name) action.

## Settings

Covers and dimmers have settings per channel: **Settings → Devices & services → Feller zeptrionAir → Configure**, then choose a channel. See [Options](Options).
