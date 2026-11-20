<!-- languages --> [English](Keys-events-and-LEDs) · **Deutsch** · [Français](fr-Touches-evenements-et-LED) · [Italiano](it-Tasti-eventi-e-LED)

# Tasten, Ereignisse und LEDs

## Tastenereignisse

Ein zApp mit einer **Smartfront** erhält eine Ereignis-Entität pro verwendeter Taste: *Taste N* für Tasten, die einen Kanal steuern, *Smart-Taste N* für Smart-Tasten. Jede löst **press** aus, wenn die Taste gedrückt wird, und **release**, wenn sie losgelassen wird, innerhalb von Sekundenbruchteilen.

Das Ereignis trägt diese Attribute:

| Attribut | Bedeutung |
|---|---|
| `event_type` | `press` oder `release` |
| `function` | `channel` (die Taste steuert einen Kanal), `smartbutton` oder `unknown` |
| `code` | der rohe Tastenfunktionscode aus dem zApp |
| `channels` | die Kanäle, welche die Taste steuert (nur Kanaltasten) |
| `direction` | `up` oder `down` bei Tasten, die eine Store hoch- oder herunterfahren (nur Kanaltasten) |

Die Taste macht weiterhin, was sie im zApp macht. Mit dem Ereignis können Sie **zusätzlich** etwas in Home Assistant auslösen.

### Ereignisse in Automationen verwenden

Lösen Sie auf den Zustand der Ereignis-Entität aus und prüfen Sie den Ereignistyp:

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

Lange Tastendrücke: Warten Sie auf das `release` und messen Sie die Zeit zwischen beiden Ereignissen, oder lösen Sie auf `press` aus und verwenden Sie ein `wait_for_trigger` auf `release` mit einem Timeout. Siehe [Automationsbeispiele](de-Automationsbeispiele).

## Smartfront-LEDs

Jede verwendete Taste hat eine LED. Die Licht-Entitäten **LED N** (standardmässig deaktiviert) setzen ihre **Hintergrundfarbe**: die Farbe, welche die LED zeigt, wenn das zApp sie nicht für eigene Anzeigen verwendet. Verwenden Sie sie als kleine Statusanzeigen, zum Beispiel rot hinter einer Taste, solange ein Fenster offen ist.

- Das Einschalten eines LED-Lichts setzt eine Farbe und Helligkeit; das Ausschalten setzt Schwarz (dunkel).
- Das zApp verwendet die LED weiterhin für eigene Anzeigen (Tastenrückmeldung, Programmierung) und kehrt danach zur Hintergrundfarbe zurück.
- **LED-Änderung rückgängig** (eine Taste, standardmässig deaktiviert) stellt die Farbe vor der letzten über Home Assistant vorgenommenen Änderung wieder her. Sie merkt sich die letzten 20 Änderungen.

```yaml
action: light.turn_on
target:
  entity_id: light.office_led_3
data:
  rgb_color: [255, 0, 0]
  brightness: 80
```
