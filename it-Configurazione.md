[English](Setup) · [Deutsch](de-Einrichtung) · [Français](fr-Configuration) · **Italiano** <!-- languages -->

# Configurazione

## Aggiungere uno zApp

**Automaticamente:** gli zApp presenti nella rete vengono rilevati (mDNS `_zapp._tcp`, `_http._tcp` per i firmware meno recenti, e DHCP). Compaiono sotto **Impostazioni → Dispositivi e servizi** come *Rilevati*. Fare clic su **Aggiungi** e confermare.

**Manualmente:** **Impostazioni → Dispositivi e servizi → Aggiungi integrazione → Feller zeptrionAir**, poi inserire il nome host o l'indirizzo IP dello zApp, ad esempio `zapp-12345678` o `192.168.1.50`.

Aggiungere ogni zApp una sola volta. Ogni zApp costituisce una voce a sé.

> **Suggerimento:** assegnare a ogni zApp un indirizzo IP fisso (una prenotazione DHCP nel router). Il rilevamento non funziona sempre attraverso reti Wi-Fi o VLAN diverse, e alcuni zApp vi rispondono male.

## Modificare l'indirizzo

Quando uno zApp rilevato riceve un nuovo indirizzo IP, l'integrazione lo aggiorna da sola. Per modificarlo manualmente: **Impostazioni → Dispositivi e servizi → Feller zeptrionAir**, menu **⋮** della voce → **Riconfigura**, poi inserire il nuovo indirizzo. L'indirizzo deve appartenere allo stesso zApp.

## Dispositivi ed entità

Ogni zApp diventa un **dispositivo** (l'hub). Ogni canale utilizzato diventa un proprio dispositivo, che porta il nome del canale, con la luce o la tenda come entità principale. La stanza memorizzata nello zApp (il suo *gruppo*) viene proposta come area.

**Per zApp:**

| Entità | Abilitata per impostazione predefinita | Pagina |
|---|---|---|
| Eventi *Tasto N* / *Tasto Smart N* (con uno Smartfront) | sì | [Tasti, eventi e LED](it-Tasti-eventi-e-LED) |
| Luci *LED N* e *Annulla modifica LED* (con uno Smartfront) | no | [Tasti, eventi e LED](it-Tasti-eventi-e-LED#led-dello-smartfront) |
| Pulsante *Riconnetti* | sì | [Risoluzione dei problemi](it-Risoluzione-dei-problemi#riconnetti) |
| *Segnale Wi-Fi*, *Temperatura del dispositivo* | no | [Risoluzione dei problemi](it-Risoluzione-dei-problemi#sensori-diagnostici) |
| *Connessioni*, *Interruzioni brevi*, *Interruzioni lunghe* | no | [Risoluzione dei problemi](it-Risoluzione-dei-problemi#sensori-diagnostici) |
| Illuminamento, umidità (solo frontali con sensori, non testato) | sì | |

**Per canale:**

| Entità | Abilitata per impostazione predefinita | Pagina |
|---|---|---|
| La luce o la tenda | sì | [Luci e dimmer](it-Luci-e-dimmer), [Tapparelle](it-Tapparelle) |
| Pulsanti *Richiama scena 1–4*, *Salva scena 1–4* | no | [Scene](it-Scene) |
| Pulsanti *Passo su*, *Passo giù*, *Calibra* (tende) | sì | [Tapparelle](it-Tapparelle) |

Per abilitare un'entità disabilitata per impostazione predefinita: aprire la pagina del dispositivo, fare clic sulla riga delle entità nascoste (*+N entità non mostrate*), selezionare l'entità, poi **⚙ → Abilitato**.

## ID delle entità

Home Assistant genera gli ID delle entità dall'area e dal nome del canale. Un canale "Kitchen Shade" nell'area "Kitchen" diventa `cover.kitchen_kitchen_shade`. Ogni ID di entità può essere rinominato nelle relative impostazioni. Gli esempi di questo wiki usano ID brevi come `cover.office_shade`.

## Nomi nello zApp

I nomi e i gruppi dei canali provengono dallo zApp (impostati con l'app Feller zeptrion). Per riscrivere nello zApp i nomi usati in Home Assistant, usare l'azione [`zeptrionair.write_name`](it-Azioni#scrivi-il-nome-nello-zapp).

## Impostazioni

Le tende e i dimmer hanno impostazioni per canale: **Impostazioni → Dispositivi e servizi → Feller zeptrionAir → Configura**, poi scegliere un canale. Vedere [Opzioni](it-Opzioni).
