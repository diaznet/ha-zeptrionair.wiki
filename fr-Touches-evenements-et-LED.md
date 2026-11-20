[English](Keys-events-and-LEDs) · [Deutsch](de-Tasten-Ereignisse-und-LEDs) · **Français** · [Italiano](it-Tasti-eventi-e-LED) <!-- languages -->

# Touches, événements et LED

## Événements des touches

Un zApp équipé d'une **Smartfront** obtient une entité événement par touche utilisée : *Touche N* pour les touches qui commandent un canal, *Touche Smart N* pour les touches Smart. Chacune déclenche **press** lorsque la touche est pressée et **release** lorsqu'elle est relâchée, en une fraction de seconde.

L'événement comporte ces attributs :

| Attribut | Signification |
|---|---|
| `event_type` | `press` ou `release` |
| `function` | `channel` (la touche commande un canal), `smartbutton` ou `unknown` |
| `code` | le code brut de la fonction de la touche fourni par le zApp |
| `channels` | les canaux que la touche commande (touches de canal uniquement) |
| `direction` | `up` ou `down` pour les touches qui font monter ou descendre un store (touches de canal uniquement) |

La touche continue de faire ce qu'elle fait dans le zApp. L'événement vous permet de faire **en plus** quelque chose dans Home Assistant.

### Utiliser les événements dans les automatisations

Déclenchez sur l'état de l'entité événement et vérifiez le type d'événement :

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

Appuis longs : attendez le `release` et mesurez le temps entre les deux événements, ou déclenchez sur `press` et utilisez un `wait_for_trigger` sur `release` avec un délai d'expiration. Voir [Exemples d'automatisations](fr-Exemples-d-automatisations).

## LED Smartfront

Chaque touche utilisée possède une LED. Les entités lumière **LED N** (désactivées par défaut) en règlent la **couleur de fond** : la couleur que la LED affiche lorsque le zApp ne l'utilise pas pour ses propres indications. Utilisez-les comme petits voyants d'état, par exemple en rouge derrière une touche tant qu'une fenêtre est ouverte.

- Allumer une lumière LED règle une couleur et une luminosité ; l'éteindre règle le noir (éteinte).
- Le zApp continue d'utiliser la LED pour ses propres indications (retour des touches, programmation) et revient ensuite à la couleur de fond.
- **Annuler le changement de LED** (un bouton, désactivé par défaut) rétablit la couleur d'avant le dernier changement effectué via Home Assistant. Il mémorise les 20 derniers changements.

```yaml
action: light.turn_on
target:
  entity_id: light.office_led_3
data:
  rgb_color: [255, 0, 0]
  brightness: 80
```
