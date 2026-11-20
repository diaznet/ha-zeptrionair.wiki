**English** · [Deutsch](de-Automationsbeispiele) · [Français](fr-Exemples-d-automatisations) · [Italiano](it-Esempi-di-automazioni) <!-- languages -->

# Automation examples

Ready-made automations. Replace the entity IDs with yours; event entities of keys are on the zApp device (see [Keys, events and LEDs](Keys-events-and-LEDs)). Paste each into **Settings → Automations → Create automation → ⋮ → Edit in YAML**.

## A wall key also switches a light elsewhere

The key keeps controlling its own channel; the automation also toggles the terrace light.

```yaml
alias: Office key 3 also toggles the terrace
triggers:
  - trigger: state
    entity_id: event.office_key_3
    not_from: unavailable
conditions:
  - condition: state
    entity_id: event.office_key_3
    attribute: event_type
    state: press
actions:
  - action: light.toggle
    target:
      entity_id: light.terrace
mode: single
```

## Short and long press

A short press toggles a light, holding the key for more than a second switches all office lights off.

```yaml
alias: Smartbutton 4 short and long press
triggers:
  - trigger: state
    entity_id: event.office_smartbutton_4
    not_from: unavailable
conditions:
  - condition: state
    entity_id: event.office_smartbutton_4
    attribute: event_type
    state: press
actions:
  - wait_for_trigger:
      - trigger: state
        entity_id: event.office_smartbutton_4
        attribute: event_type
        to: release
    timeout: "00:00:01"
    continue_on_timeout: true
  - if:
      - condition: template
        value_template: "{{ wait.trigger is none }}"  # not released within 1 s: long press
    then:
      - action: light.turn_off
        target:
          area_id: office
    else:
      - action: light.toggle
        target:
          entity_id: light.office_desk
mode: single
```

## Shades to a scene at sunset

Recalls scene 1 stored on the zApps. The zApps drive the shades themselves, exactly like the scene keys on the wall.

```yaml
alias: Shades to evening scene
triggers:
  - trigger: sun
    event: sunset
actions:
  - action: zeptrionair.recall_scene
    target:
      entity_id:
        - cover.office_shade
        - cover.living_room_shade
    data:
      scene: 1
```

## Blinds half down with open slats in the afternoon

Needs [position estimation](Covers#position-estimation) and a [slat tilt time](Slats).

```yaml
alias: Afternoon sun protection
triggers:
  - trigger: time
    at: "14:00:00"
actions:
  - action: cover.set_cover_position
    target:
      entity_id: cover.office_blinds
    data:
      position: 50
  - delay: "00:00:02"  # let the run start
  - wait_template: "{{ not is_state('cover.office_blinds', ['opening', 'closing']) }}"
    timeout: "00:01:00"
  - action: cover.set_cover_tilt_position
    target:
      entity_id: cover.office_blinds
    data:
      tilt_position: 60
```

## A Smartfront LED shows an open window

Needs the *LED 3* light of the zApp enabled.

```yaml
alias: LED red while the window is open
triggers:
  - trigger: state
    entity_id: binary_sensor.office_window
actions:
  - if:
      - condition: state
        entity_id: binary_sensor.office_window
        state: "on"
    then:
      - action: light.turn_on
        target:
          entity_id: light.office_led_3
        data:
          rgb_color: [255, 0, 0]
          brightness: 60
    else:
      - action: light.turn_off
        target:
          entity_id: light.office_led_3
```

## Warn about a zApp with a bad connection

Needs the *Long outages* sensor enabled.

```yaml
alias: zApp connection problems
triggers:
  - trigger: state
    entity_id: sensor.office_long_outages
conditions:
  - condition: template
    value_template: >
      {{ trigger.from_state.state | int(0) < trigger.to_state.state | int(0) }}
actions:
  - action: persistent_notification.create
    data:
      title: zApp offline
      message: "The office zApp was unreachable for more than a minute."
```
