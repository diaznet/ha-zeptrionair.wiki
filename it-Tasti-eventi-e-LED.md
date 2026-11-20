<!-- languages --> [English](Keys-events-and-LEDs) · [Deutsch](de-Tasten-Ereignisse-und-LEDs) · [Français](fr-Touches-evenements-et-LED) · **Italiano**

# Tasti, eventi e LED

## Eventi dei tasti

Uno zApp con uno **Smartfront** riceve un'entità evento per ogni tasto utilizzato: *Tasto N* per i tasti che comandano un canale, *Tasto Smart N* per i tasti Smart. Ciascuna genera **press** quando il tasto viene premuto e **release** quando viene rilasciato, in una frazione di secondo.

L'evento contiene questi attributi:

| Attributo | Significato |
|---|---|
| `event_type` | `press` o `release` |
| `function` | `channel` (il tasto comanda un canale), `smartbutton` o `unknown` |
| `code` | il codice grezzo della funzione del tasto fornito dallo zApp |
| `channels` | i canali comandati dal tasto (solo tasti di canale) |
| `direction` | `up` o `down` per i tasti che muovono una tenda verso l'alto o verso il basso (solo tasti di canale) |

Il tasto continua a svolgere la sua funzione nello zApp. L'evento permette di fare **anche** qualcosa in Home Assistant.

### Usare gli eventi nelle automazioni

Usare come attivazione lo stato dell'entità evento e verificare il tipo di evento:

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

Pressioni lunghe: attendere il `release` e misurare il tempo tra i due eventi, oppure attivare su `press` e usare un `wait_for_trigger` su `release` con un timeout. Vedere [Esempi di automazioni](it-Esempi-di-automazioni).

## LED dello Smartfront

Ogni tasto utilizzato ha un LED. Le entità luce **LED N** (disabilitate per impostazione predefinita) ne impostano il **colore di sfondo**: il colore che il LED mostra quando lo zApp non lo usa per le proprie segnalazioni. Usarle come piccole spie di stato, ad esempio rosso dietro un tasto mentre una finestra è aperta.

- Accendere una luce LED imposta un colore e una luminosità; spegnerla imposta il nero (spento).
- Lo zApp continua a usare il LED per le proprie segnalazioni (riscontro dei tasti, programmazione) e torna poi al colore di sfondo.
- **Annulla modifica LED** (un pulsante, disabilitato per impostazione predefinita) ripristina il colore precedente all'ultima modifica fatta tramite Home Assistant. Ricorda le ultime 20 modifiche.

```yaml
action: light.turn_on
target:
  entity_id: light.office_led_3
data:
  rgb_color: [255, 0, 0]
  brightness: 80
```
