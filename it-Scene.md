<!-- languages --> [English](Scenes) · [Deutsch](de-Szenen) · [Français](fr-Scenes) · **Italiano**

# Scene

Ogni canale di uno zApp memorizza **4 scene**. Sono memorizzate nello zApp stesso e sono le stesse scene che si salvano e richiamano con i tasti scena a parete o nell'app Feller zeptrion.

## Richiamare e salvare

- **Pulsanti:** ogni canale ha i pulsanti *Richiama scena 1–4* e *Salva scena 1–4*. Sono disabilitati per impostazione predefinita; abilitare quelli necessari (vedere [Configurazione](it-Configurazione#dispositivi-ed-entità)).
- **Azioni:** [`zeptrionair.recall_scene`](it-Azioni#richiama-scena) e [`zeptrionair.store_scene`](it-Azioni#salva-scena), per luci e tende, anche più di una alla volta.

**Il salvataggio** memorizza lo stato attuale come quella scena, come tenendo premuto un tasto scena a parete. Sostituisce quanto memorizzato in precedenza.

## Scene sulle luci

Una scena di una luce è acceso o spento (e la luminosità per i dimmer). Richiamarla accende o spegne la luce. Home Assistant ricorda la luminosità delle scene dei dimmer salvate tramite Home Assistant.

## Scene sulle tende

Lo zApp non memorizza una posizione. Memorizza **"il finecorsa da cui proveniva la tenda, più il tempo di funzionamento del motore da lì"**. Questo spiega il comportamento dei richiami:

- **Richiamata da quel finecorsa:** una sola corsa, direttamente alla scena.
- **Richiamata da qualsiasi altro punto:** lo zApp va prima a quel finecorsa, fa una pausa di circa mezzo secondo, poi torna indietro per il tempo memorizzato.

Un richiamo può quindi far salire prima la tenda e poi farla scendere fino alla scena. È normale.

### Salvare le scene partendo dall'alto

Feller consiglia di salvare una scena di una tenda a lamelle dopo averla portata prima completamente in alto, poi giù fino all'altezza desiderata. La scena termina quindi con una corsa verso il basso, che chiude anche le lamelle sempre allo stesso modo.

Quando si salva una scena tramite Home Assistant su una tenda a lamelle la cui posizione è nota e che proveniva per ultima dal basso, l'integrazione lo fa automaticamente: sale completamente, torna giù alla stessa altezza e poi salva la scena. Una notifica mostra l'avanzamento.

### Seguire i richiami

Con la [stima della posizione](it-Tapparelle#stima-della-posizione) attivata:

- **Le scene salvate tramite Home Assistant** vengono ricordate (attributo `scene_1` … `scene_4`, ad es. `up + 13.9 s`). Il loro richiamo viene seguito esattamente, entrambe le corse, e la tenda termina nella posizione memorizzata.
- **Le scene richiamate altrove** (tasto a parete, app, un altro zApp) vengono seguite quando la prima corsa può essere riconosciuta dalla sua durata (ha raggiunto un finecorsa). La seconda corsa viene poi seguita come qualsiasi altra corsa.
- **Le scene salvate altrove** non sono note a Home Assistant. Il loro richiamo viene seguito corsa per corsa; se una corsa non può essere interpretata, la posizione diventa sconosciuta fino alla corsa completa successiva.

## Esempi

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

```yaml
action: zeptrionair.recall_scene
target:
  entity_id:
    - cover.office_shade
    - light.office_ceiling
data:
  scene: 2
```

Altri esempi in [Esempi di automazioni](it-Esempi-di-automazioni).
