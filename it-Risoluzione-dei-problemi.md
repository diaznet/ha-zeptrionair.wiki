<!-- languages --> [English](Troubleshooting) · [Deutsch](de-Fehlerbehebung) · [Français](fr-Depannage) · **Italiano**

# Risoluzione dei problemi

## Uno zApp non viene rilevato

- Il rilevamento usa mDNS, che non sempre attraversa reti Wi-Fi, VLAN o reti ospiti diverse. Aggiungere lo zApp manualmente tramite il suo indirizzo IP (vedere [Configurazione](it-Configurazione#aggiungere-uno-zapp)).
- L'indirizzo IP si trova nell'elenco dei client del router; gli zApp sono di solito denominati `zapp-` seguito dal numero di serie.
- Assegnare a ogni zApp un indirizzo IP fisso (prenotazione DHCP).

## *Impossibile connettersi a un dispositivo zeptrionAir a questo indirizzo*

- Verificare che Home Assistant e lo zApp si trovino nella stessa rete, oppure che il firewall consenta HTTP (porta 80) da Home Assistant verso lo zApp.
- Aprire `http://<address>/zrap/id` in un browser nella stessa rete: uno zApp risponde con un breve documento XML.
- Se lo zApp non risponde affatto, togliergli brevemente l'alimentazione (l'interruttore automatico). Non può essere riavviato a distanza.

## Le entità non sono disponibili

L'integrazione mantiene una connessione attiva con ogni zApp. Quando si interrompe, le entità rimangono disponibili per **60 secondi** e si ripristinano da sole quando lo zApp torna raggiungibile. Diventano non disponibili solo dopo un'interruzione più lunga.

- Verificare il segnale Wi-Fi dello zApp (il sensore *Segnale Wi-Fi*, vedere sotto) e i contatori *Interruzioni brevi* / *Interruzioni lunghe*.
- Premere **Riconnetti** (vedere sotto).
- Se l'indirizzo dello zApp è cambiato, vedere [Modificare l'indirizzo](it-Configurazione#modificare-lindirizzo).

## Riconnetti

Il pulsante **Riconnetti** sul dispositivo zApp ricarica quello zApp in Home Assistant: nuova connessione, stati aggiornati, stesse entità. Rimane utilizzabile mentre lo zApp non è disponibile. Non riavvia lo zApp stesso.

## Sensori diagnostici

Questi sensori sono disabilitati per impostazione predefinita; abilitarli nella pagina del dispositivo zApp (vedere [Configurazione](it-Configurazione#dispositivi-ed-entità)).

| Sensore | Significato |
|---|---|
| *Segnale Wi-Fi* | intensità del segnale in dBm |
| *Temperatura del dispositivo* | temperatura all'interno dello zApp |
| *Connessioni* | quante volte è stata stabilita la connessione attiva da quando lo zApp è stato caricato (avvio di Home Assistant, ricaricamento o *Riconnetti*) |
| *Interruzioni brevi* | interruzioni della connessione ripristinate entro 60 s (le entità sono rimaste disponibili) |
| *Interruzioni lunghe* | interruzioni della connessione durate più a lungo |

Molte interruzioni brevi indicano un segnale Wi-Fi debole.

## Tende

| Sintomo | Causa e soluzione |
|---|---|
| Stato *sconosciuto* | Non è stato possibile determinare la direzione di una corsa (ad es. una scena o un tasto Smart su un altro zApp, mentre la tenda non si trovava a un finecorsa). Aprire o chiudere completamente la tenda una volta. |
| Nessuna posizione, *imposta posizione* mancante | La stima della posizione è disattivata. [Calibrare](it-Tapparelle#1-calibrare-consigliato) la tenda. |
| *La posizione attuale è sconosciuta* | Aprire o chiudere completamente la tenda una volta, poi impostare di nuovo la posizione. |
| La posizione si discosta | Calibrare di nuovo. Ogni corsa completa fino a un finecorsa corregge la posizione. |
| *…: la sequenza è stata interrotta. Nulla è stato modificato.* | La tenda è stata fermata o invertita durante la calibrazione, oppure non è partita. Ricominciare e non toccarla per tre corse complete. |
| *… sta già eseguendo una calibrazione o una sequenza di scena* | Attendere che la calibrazione o il salvataggio della scena in corso termini. |

## Dimmer

Luminosità troppo alta o troppo bassa: regolare *Tempo di regolazione completo* (vedere [Opzioni](it-Opzioni#dimmer)). La luminosità modificata a parete non viene rilevata (vedere [Luci e dimmer](it-Luci-e-dimmer#dimmer)).

## Log di debug

Aggiungere quanto segue a `configuration.yaml` e riavviare, oppure abilitare il log di debug dalla pagina dell'integrazione (**⋮ → Abilita la registrazione di debug**):

```yaml
logger:
  logs:
    custom_components.zeptrionair: debug
    zeptrionair_api: debug
```

## Testare uno zApp senza Home Assistant

La libreria [zeptrionair-api](https://github.com/diaznet/zeptrionair-api) dispone di uno strumento a riga di comando:

```bash
pip install "zeptrionair-api[cli]"
zeptrion info 192.168.1.50    # dispositivo, canali, frontale
zeptrion watch 192.168.1.50   # pressioni dei tasti e modifiche dei canali in tempo reale
```

## Segnalare un problema

[Aprire una segnalazione](https://github.com/diaznet/ha-zeptrionair/issues) con:

1. le versioni di Home Assistant e dell'integrazione;
2. un **download della diagnostica**: pagina del dispositivo zApp → **⋮ → Scarica diagnostica**. Host, numero di serie, indirizzo MAC, nomi e gruppi ne vengono rimossi;
3. se possibile, un log di debug del problema.
