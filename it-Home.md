[English](Home) · [Deutsch](de-Startseite) · [Français](fr-Accueil) · **Italiano** <!-- languages -->

# Feller zeptrionAir per Home Assistant

Un'integrazione personalizzata per gli interruttori Wi-Fi **Feller zeptrionAir** (zApp 3340-2-x e 3340-4-x). Funziona interamente in locale: nessun cloud, nessun account. Le pressioni sugli interruttori a parete compaiono in Home Assistant in una frazione di secondo, perché lo zApp trasmette ogni modifica.

**Cosa offre:**
- **Luci:** canali on/off e dimmer (sperimentale).
- **Tende:** tende a lamelle, tapparelle e tende da sole. *Aperta/chiusa* viene rilevato dai finecorsa senza alcuna configurazione. La posizione viene stimata dai tempi di corsa, che l'integrazione misura automaticamente. Le tende a lamelle dispongono dei comandi per le lamelle.
- **Scene:** richiamare e salvare le 4 scene di ogni canale. Le scene richiamate a parete vengono seguite.
- **Tasti:** un evento per ogni tasto dello Smartfront e ogni tasto Smart, per le automazioni.
- **Tasti Smart:** programmarli da Home Assistant. In seguito funzionano senza Home Assistant.
- **LED dello Smartfront:** usare il LED dietro ogni tasto come piccola spia di stato.

## Documentazione

| Pagina | Da leggere per… |
|---|---|
| [Installazione](it-Installazione) | installare, aggiornare o rimuovere l'integrazione |
| [Configurazione](it-Configurazione) | aggiungere gli zApp e capire i dispositivi e le entità ottenuti |
| [Luci e dimmer](it-Luci-e-dimmer) | comandare luci on/off e dimmer |
| [Tapparelle](it-Tapparelle) | ottenere aperta/chiusa e la posizione di tende a lamelle, tapparelle e tende da sole |
| [Lamelle](it-Lamelle) | orientare le lamelle di una tenda |
| [Scene](it-Scene) | salvare e richiamare le scene memorizzate nello zApp |
| [Tasti, eventi e LED](it-Tasti-eventi-e-LED) | reagire alla pressione dei tasti e usare i LED dello Smartfront |
| [Tasti Smart](it-Smartbutton) | programmare un tasto Smart da Home Assistant |
| [Azioni](it-Azioni) | consultare tutte le azioni e i relativi campi |
| [Esempi di automazioni](it-Esempi-di-automazioni) | copiare automazioni pronte all'uso |
| [Opzioni](it-Opzioni) | consultare tutte le impostazioni e i relativi valori predefiniti |
| [Risoluzione dei problemi](it-Risoluzione-dei-problemi) | risolvere problemi di rilevamento, di connessione o delle tende |
| [FAQ](it-FAQ) | trovare risposte rapide |

## Hardware supportato

| Hardware | Stato |
|---|---|
| 3340-2-B, firmware 01.08.28: luci on/off, tende a lamelle e tapparelle, Smartfront | testato su dispositivi reali |
| 3340-2-A, 3340-4-A/B, dimmer, tende da sole, frontali con sensori, firmware precedente a 01.08 | dovrebbe funzionare, **non testato** |

Si dispone di hardware non testato? [Aprire una segnalazione](https://github.com/diaznet/ha-zeptrionair/issues) allegando un download della diagnostica (vedere [Risoluzione dei problemi](it-Risoluzione-dei-problemi#segnalare-un-problema)).

Richiede Home Assistant **2025.2** o successivo. Non affiliato a Feller AG né approvato da essa.
