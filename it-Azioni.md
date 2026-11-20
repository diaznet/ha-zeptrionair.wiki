<!-- languages --> [English](Actions) · [Deutsch](de-Aktionen) · [Français](fr-Actions) · **Italiano**

# Azioni

Tutte le azioni dell'integrazione, con i relativi campi. Usarle in **Strumenti per sviluppatori → Azioni**, negli script e nelle automazioni. I target possono essere entità, dispositivi o aree; vengono usate solo le luci e le tende zeptrionAir.

| Azione | Target | Descrizione |
|---|---|---|
| [`zeptrionair.store_scene`](#salva-scena) | luci, tende | salvare lo stato attuale come scena 1–4 |
| [`zeptrionair.recall_scene`](#richiama-scena) | luci, tende | richiamare la scena 1–4 |
| [`zeptrionair.move_step`](#muovi-la-tenda-di-un-passo) | tende | muovere una tenda per un breve tempo |
| [`zeptrionair.calibrate`](#calibra-la-tenda) | tende | misurare i tempi di corsa |
| [`zeptrionair.write_name`](#scrivi-il-nome-nello-zapp) | luci, tende | scrivere nome e gruppo nello zApp |
| [`zeptrionair.program_smartbutton`](#programma-tasto-smart) | uno zApp | programmare un tasto Smart |

## Salva scena

`zeptrionair.store_scene` salva lo stato attuale nello zApp come scena 1–4, come tenendo premuto un tasto scena a parete. Il contenuto precedente di quella scena viene sostituito. Per le tende a lamelle, vedere [Salvare le scene partendo dall'alto](it-Scene#salvare-le-scene-partendo-dallalto).

| Campo | Obbligatorio | Descrizione |
|---|---|---|
| `scene` | sì | numero di scena 1–4 |

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

## Richiama scena

`zeptrionair.recall_scene` richiama la scena 1–4 memorizzata nello zApp. Vedere [Scene](it-Scene).

| Campo | Obbligatorio | Descrizione |
|---|---|---|
| `scene` | sì | numero di scena 1–4 |

```yaml
action: zeptrionair.recall_scene
target:
  area_id: office
data:
  scene: 2
```

## Muovi la tenda di un passo

`zeptrionair.move_step` muove una tenda per un breve tempo, ad esempio per orientare le lamelle di una tenda a lamelle.

| Campo | Obbligatorio | Descrizione |
|---|---|---|
| `direction` | sì | `up` o `down` |
| `duration` | no | millisecondi, 100–32000. Predefinito: l'opzione *Durata di un passo* della tenda (250 ms) |

```yaml
action: zeptrionair.move_step
target:
  entity_id: cover.office_blinds
data:
  direction: down
  duration: 600
```

## Calibra la tenda

`zeptrionair.calibrate` misura entrambi i tempi di corsa, come il pulsante *Calibra*: completamente su, giù e su, poi ritorno alla posizione precedente. Fermare o invertire la tenda interrompe senza modifiche. Una notifica mostra il risultato. Nessun campo. Vedere [Tapparelle](it-Tapparelle#1-calibrare-consigliato).

```yaml
action: zeptrionair.calibrate
target:
  entity_id: cover.office_shade
```

L'azione termina subito; la calibrazione prosegue in background. Una tenda in movimento, oppure già impegnata in una calibrazione o nel salvataggio di una scena, risponde con un errore.

## Scrivi il nome nello zApp

`zeptrionair.write_name` scrive un nome e un gruppo (stanza) nello zApp, così l'app Feller zeptrion mostra gli stessi nomi di Home Assistant.

| Campo | Obbligatorio | Descrizione |
|---|---|---|
| `name` | no | nome da scrivere. Predefinito: il nome del dispositivo del canale in Home Assistant |
| `group` | no | gruppo (stanza) da scrivere. Predefinito: l'area del dispositivo |

Ciascuno è al massimo di 32 byte; i testi più lunghi vengono troncati. Le lettere accentate occupano 2 byte.

```yaml
action: zeptrionair.write_name
target:
  entity_id: cover.office_shade
```

## Programma tasto Smart

`zeptrionair.program_smartbutton` programma un tasto Smart di uno zApp. **Il programma precedente del tasto viene sostituito e non può essere riletto.** Vedere [Tasti Smart](it-Smartbutton) per la procedura.

| Campo | Obbligatorio | Descrizione |
|---|---|---|
| `device_id` | sì | lo zApp (dispositivo hub) il cui tasto Smart viene programmato |
| `commands` | no* | elenco di `{entity_id, command}` per luci e tende di qualsiasi zApp. Comandi: `on`, `off`, `toggle`, `stop`, `open`, `close`, `recall_s1`–`recall_s4`, `dim_up`, `dim_down`, `move_open`, `move_close` e quelli temporizzati come `move_close_5000` |
| `requests` | no* | richieste grezze nel formato Feller (`req`, `loc`, `pth`, `bdy`, `typ`, `hdr`, `prt`) |
| `wait` | no | secondi per premere il tasto Smart, 10–120 (predefinito 60) |

\* Almeno un comando o una richiesta. L'intero programma è al massimo di 730 byte.

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
```

## Azioni standard

Funzionano anche le consuete azioni di Home Assistant: `light.turn_on` / `turn_off` / `toggle` (con `brightness` per i dimmer), `cover.open_cover` / `close_cover` / `stop_cover` / `set_cover_position` e le azioni di orientamento per le tende con un [tempo di orientamento](it-Lamelle).
