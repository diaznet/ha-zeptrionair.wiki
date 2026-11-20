<!-- languages --> [English](Automation-examples) · **Deutsch** · [Français](fr-Exemples-d-automatisations) · [Italiano](it-Esempi-di-automazioni)

# Automationsbeispiele

Fertige Automationen. Ersetzen Sie die Entitäts-IDs durch Ihre eigenen; die Ereignis-Entitäten der Tasten befinden sich am zApp-Gerät (siehe [Tasten, Ereignisse und LEDs](de-Tasten-Ereignisse-und-LEDs)). Fügen Sie jede unter **Einstellungen → Automationen & Szenen → Automation erstellen → ⋮ → In YAML bearbeiten** ein.

## Eine Wandtaste schaltet zusätzlich ein Licht an anderer Stelle

Die Taste steuert weiterhin ihren eigenen Kanal; die Automation schaltet zusätzlich das Terrassenlicht um.

```yaml
alias: Büro-Taste 3 schaltet auch die Terrasse um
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

## Kurzer und langer Tastendruck

Ein kurzer Druck schaltet ein Licht um, das Halten der Taste länger als eine Sekunde schaltet alle Bürolichter aus.

```yaml
alias: Smart-Taste 4 kurzer und langer Druck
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
        value_template: "{{ wait.trigger is none }}"  # nicht innerhalb 1 s losgelassen: langer Druck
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

## Storen bei Sonnenuntergang auf eine Szene

Ruft die in den zApps gespeicherte Szene 1 ab. Die zApps fahren die Storen selbst, genau wie die Szenentasten an der Wand.

```yaml
alias: Storen auf Abendszene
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

## Lamellenstoren am Nachmittag halb herunter mit offenen Lamellen

Erfordert die [Positionsschätzung](de-Storen#positionsschätzung) und eine [Lamellen-Wendezeit](de-Lamellen).

```yaml
alias: Sonnenschutz am Nachmittag
triggers:
  - trigger: time
    at: "14:00:00"
actions:
  - action: cover.set_cover_position
    target:
      entity_id: cover.office_blinds
    data:
      position: 50
  - delay: "00:00:02"  # die Fahrt starten lassen
  - wait_template: "{{ not is_state('cover.office_blinds', ['opening', 'closing']) }}"
    timeout: "00:01:00"
  - action: cover.set_cover_tilt_position
    target:
      entity_id: cover.office_blinds
    data:
      tilt_position: 60
```

## Eine Smartfront-LED zeigt ein offenes Fenster an

Erfordert das aktivierte Licht *LED 3* des zApp.

```yaml
alias: LED rot, solange das Fenster offen ist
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

## Vor einem zApp mit schlechter Verbindung warnen

Erfordert den aktivierten Sensor *Lange Unterbrüche*.

```yaml
alias: zApp-Verbindungsprobleme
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
      message: "Das Büro-zApp war länger als eine Minute nicht erreichbar."
```
