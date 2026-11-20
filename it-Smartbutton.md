[English](Smartbuttons) · [Deutsch](de-Smartbuttons) · [Français](fr-Smartbuttons) · **Italiano** <!-- languages -->

# Tasti Smart

Un **tasto Smart** (Smartbutton) è un tasto di uno Smartfront che, quando viene premuto, invia richieste HTTP ad altri zApp (o ad altri dispositivi). Funziona direttamente tra i dispositivi, anche quando Home Assistant è spento. L'integrazione può programmare i tasti Smart, come fa l'app Feller zeptrion.

> **Non ancora verificato su hardware reale.** La programmazione segue l'API documentata di Feller ed è testata con un dispositivo simulato. Le segnalazioni sono benvenute.

> ⚠️ **La programmazione sostituisce il programma precedente del tasto.** Lo zApp non può restituire il vecchio programma, quindi non è possibile ripristinarlo. Programmare solo un tasto Smart che si è disposti a sovrascrivere.

Ogni tasto Smart ha anche un'entità evento *Tasto Smart N*, così è possibile usarlo nelle automazioni senza programmarlo affatto. Vedere [Tasti, eventi e LED](it-Tasti-eventi-e-LED).

## Programmare un tasto Smart

1. Chiamare l'azione [`zeptrionair.program_smartbutton`](it-Azioni#programma-tasto-smart) (**Strumenti per sviluppatori → Azioni**, oppure uno script). Scegliere lo **zApp** che ha il tasto Smart ed elencare i comandi.
2. L'integrazione verifica prima il programma. Se qualcosa non va (entità sconosciuta, comando non valido, troppo lungo), si interrompe con un errore e nulla lampeggia.
3. Una notifica indica *Premi entro 60 s il tasto Smart lampeggiante su ….* I tasti Smart di quello zApp lampeggiano.
4. Premere il tasto Smart da programmare.
5. Una notifica conferma: *Tasto Smart su … programmato (N richiesta/e).* Se nessun tasto Smart è stato premuto in tempo, nulla viene modificato.

Lo zApp da scegliere è il **dispositivo zApp** (l'hub), non un dispositivo di canale. Il suo frontale deve supportare i tasti Smart; altrimenti l'azione risponde *Il frontale di questo zApp non può programmare tasti Smart.*

## Comandi

Ogni comando è una luce o una tenda di **qualsiasi** zApp in Home Assistant, più ciò che le si deve inviare:

| Comando | Effetto |
|---|---|
| `on`, `off`, `toggle` | accendere o spegnere una luce |
| `open`, `close`, `stop` | muovere o fermare una tenda |
| `recall_s1` … `recall_s4` | richiamare una scena |
| `dim_up`, `dim_down` | regolare un dimmer |
| `move_open`, `move_close` | avviare il movimento di una tenda |
| `move_open_5000`, `move_close_5000` | muovere una tenda per i millisecondi indicati |

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef  # lo zApp con il tasto Smart
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
  wait: 60
```

Per trovare il `device_id` in modalità YAML: selezionare prima lo zApp nell'editor visuale, poi passare a YAML.

## Richieste grezze

Per altri dispositivi, aggiungere `requests` nel formato Feller. Ogni richiesta ha i campi `req` (metodo), `loc` (host), `pth` (percorso) e facoltativamente `bdy` (corpo), `typ` (tipo di contenuto), `hdr` (intestazioni) e `prt` (porta):

```yaml
  requests:
    - req: GET
      loc: 192.168.1.20
      pth: /api/scene/1
```

## Limite di dimensione

Uno zApp accetta al massimo **730 byte** per programma di un tasto Smart. Circa 150 byte sono fissi. Ogni comando per uno zApp non ancora presente nel programma aggiunge circa 50 byte, e ogni ulteriore comando per lo stesso zApp circa 25 byte. Ci stanno quindi circa 10 comandi per 10 zApp diversi, oppure circa 20 per canali dello stesso zApp. L'integrazione verifica la dimensione prima che qualcosa lampeggi: *Il programma è di N byte; lo zApp ne accetta al massimo 730. Usa meno comandi.*
