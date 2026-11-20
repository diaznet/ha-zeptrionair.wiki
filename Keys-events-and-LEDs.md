<!-- languages --> **English** · [Deutsch](de-Tasten-Ereignisse-und-LEDs) · [Français](fr-Touches-evenements-et-LED) · [Italiano](it-Tasti-eventi-e-LED)

# Keys, events and LEDs

## Key events

A zApp with a **Smartfront** gets one event entity per used key: *Key N* for keys that control a channel, *Smartbutton N* for Smartbuttons. Each fires **press** when the key is pressed and **release** when it is let go, within a fraction of a second.

The event carries these attributes:

| Attribute | Meaning |
|---|---|
| `event_type` | `press` or `release` |
| `function` | `channel` (the key controls a channel), `smartbutton`, or `unknown` |
| `code` | the raw key function code from the zApp |
| `channels` | the channels the key controls (channel keys only) |
| `direction` | `up` or `down` for keys that move a cover up or down (channel keys only) |

The key keeps doing what it does on the zApp. The event lets you **also** do something in Home Assistant.

### Using events in automations

Trigger on the state of the event entity, and check the event type:

```yaml
triggers:
  - trigger: state
    entity_id: event.office_key_3
conditions:
  - condition: state
    entity_id: event.office_key_3
    attribute: event_type
    state: press
actions:
  - action: light.toggle
    target:
      entity_id: light.terrace
```

Long presses: wait for the `release` and measure the time between both events, or trigger on `press` and use a `wait_for_trigger` on `release` with a timeout. See [Automation examples](Automation-examples).

## Smartfront LEDs

Each used key has an LED. The **LED N** light entities (disabled by default) set its **background colour**: the colour the LED shows when the zApp doesn't use it for its own indications. Use them as small status lights, for example red behind a key while a window is open.

- Turning an LED light on sets a colour and brightness; turning it off sets black (dark).
- The zApp keeps using the LED for its own indications (key feedback, programming) and goes back to the background colour afterwards.
- **Undo LED change** (a button, disabled by default) restores the colour from before the last change made through Home Assistant. It remembers the last 20 changes.

```yaml
action: light.turn_on
target:
  entity_id: light.office_led_3
data:
  rgb_color: [255, 0, 0]
  brightness: 80
```
