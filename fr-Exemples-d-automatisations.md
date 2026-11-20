[English](Automation-examples) · [Deutsch](de-Automationsbeispiele) · **Français** · [Italiano](it-Esempi-di-automazioni) <!-- languages -->

# Exemples d'automatisations

Des automatisations prêtes à l'emploi. Remplacez les ID d'entité par les vôtres ; les entités événement des touches se trouvent sur l'appareil zApp (voir [Touches, événements et LED](fr-Touches-evenements-et-LED)). Collez chacune dans **Paramètres → Automatisations et scènes → Créer une automatisation → ⋮ → Modifier en YAML**.

## Une touche murale commute aussi une lumière ailleurs

La touche continue de commander son propre canal ; l'automatisation commute en plus la lumière de la terrasse.

```yaml
alias: La touche 3 du bureau commute aussi la terrasse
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

## Appui court et appui long

Un appui court commute une lumière ; maintenir la touche plus d'une seconde éteint toutes les lumières du bureau.

```yaml
alias: Touche Smart 4, appui court et appui long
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
        value_template: "{{ wait.trigger is none }}"  # pas relâchée en 1 s : appui long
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

## Stores sur une scène au coucher du soleil

Rappelle la scène 1 enregistrée dans les zApps. Les zApps commandent eux-mêmes les stores, exactement comme les touches de scène au mur.

```yaml
alias: Stores sur la scène du soir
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

## Stores à lamelles à mi-hauteur avec lamelles ouvertes l'après-midi

Nécessite l'[estimation de la position](fr-Stores#estimation-de-la-position) et une [durée d'orientation des lamelles](fr-Lamelles).

```yaml
alias: Protection solaire de l'après-midi
triggers:
  - trigger: time
    at: "14:00:00"
actions:
  - action: cover.set_cover_position
    target:
      entity_id: cover.office_blinds
    data:
      position: 50
  - delay: "00:00:02"  # laisser la course démarrer
  - wait_template: "{{ not is_state('cover.office_blinds', ['opening', 'closing']) }}"
    timeout: "00:01:00"
  - action: cover.set_cover_tilt_position
    target:
      entity_id: cover.office_blinds
    data:
      tilt_position: 60
```

## Une LED Smartfront signale une fenêtre ouverte

Nécessite que la lumière *LED 3* du zApp soit activée.

```yaml
alias: LED rouge tant que la fenêtre est ouverte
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

## Avertir d'un zApp avec une mauvaise connexion

Nécessite que le capteur *Coupures longues* soit activé.

```yaml
alias: Problèmes de connexion du zApp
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
      title: zApp hors ligne
      message: "Le zApp du bureau a été injoignable pendant plus d'une minute."
```
