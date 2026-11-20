[English](Automation-examples) · [Deutsch](de-Automationsbeispiele) · [Français](fr-Exemples-d-automatisations) · **Italiano** <!-- languages -->

# Esempi di automazioni

Automazioni pronte all'uso. Sostituire gli ID delle entità con i propri; le entità evento dei tasti si trovano nel dispositivo zApp (vedere [Tasti, eventi e LED](it-Tasti-eventi-e-LED)). Incollare ciascuna in **Impostazioni → Automazioni e scene → Crea automazione → ⋮ → Modifica in YAML**.

## Un tasto a parete accende anche una luce altrove

Il tasto continua a comandare il proprio canale; l'automazione commuta anche la luce della terrazza.

```yaml
alias: Il tasto 3 dell'ufficio commuta anche la terrazza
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

## Pressione breve e lunga

Una pressione breve commuta una luce, tenere premuto il tasto per più di un secondo spegne tutte le luci dell'ufficio.

```yaml
alias: Tasto Smart 4 pressione breve e lunga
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
        value_template: "{{ wait.trigger is none }}"  # non rilasciato entro 1 s: pressione lunga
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

## Tapparelle su una scena al tramonto

Richiama la scena 1 memorizzata negli zApp. Gli zApp muovono le tapparelle da soli, esattamente come i tasti scena a parete.

```yaml
alias: Tapparelle sulla scena serale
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

## Tende a lamelle a metà con lamelle aperte nel pomeriggio

Richiede la [stima della posizione](it-Tapparelle#stima-della-posizione) e un [tempo di orientamento lamelle](it-Lamelle).

```yaml
alias: Protezione solare pomeridiana
triggers:
  - trigger: time
    at: "14:00:00"
actions:
  - action: cover.set_cover_position
    target:
      entity_id: cover.office_blinds
    data:
      position: 50
  - delay: "00:00:02"  # lasciar partire la corsa
  - wait_template: "{{ not is_state('cover.office_blinds', ['opening', 'closing']) }}"
    timeout: "00:01:00"
  - action: cover.set_cover_tilt_position
    target:
      entity_id: cover.office_blinds
    data:
      tilt_position: 60
```

## Un LED dello Smartfront segnala una finestra aperta

Richiede che la luce *LED 3* dello zApp sia abilitata.

```yaml
alias: LED rosso mentre la finestra è aperta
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

## Avvisare di uno zApp con una connessione scadente

Richiede che il sensore *Interruzioni lunghe* sia abilitato.

```yaml
alias: Problemi di connessione dello zApp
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
      title: zApp non raggiungibile
      message: "Lo zApp dell'ufficio è rimasto irraggiungibile per più di un minuto."
```
