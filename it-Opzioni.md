<!-- languages --> [English](Options) · [Deutsch](de-Optionen) · [Français](fr-Options) · **Italiano**

# Opzioni

Le tende e i dimmer hanno impostazioni per canale: **Impostazioni → Dispositivi e servizi → Feller zeptrionAir → Configura** sulla voce dello zApp, poi scegliere il canale. Le modifiche si applicano immediatamente, senza ricaricare.

Le luci on/off non hanno impostazioni. Uno zApp senza tende né dimmer risponde *Questo dispositivo non ha tende né dimmer da configurare.*

## Tende

| Impostazione | Predefinito | Intervallo | Significato |
|---|---|---|---|
| **Stima la posizione** | disattivato, attivato quando entrambi i tempi sono misurati | on/off | mostrare una posizione stimata e consentire *imposta posizione*. Vedere [Tapparelle](it-Tapparelle#stima-della-posizione) |
| **Impara i tempi di corsa** | attivato | on/off | misurare i tempi di corsa dalle corse complete tra i finecorsa che nessuno ha fermato |
| **Tempo di salita** | 30 s | 1–300 s | secondi da completamente chiusa a completamente aperta |
| **Tempo di discesa** | 30 s | 1–300 s | secondi da completamente aperta a completamente chiusa |
| **Tempo di orientamento lamelle** | 0 s (nessuna lamella) | 0–10 s | secondi necessari alle lamelle di una tenda per orientarsi completamente. Vedere [Lamelle](it-Lamelle) |
| **Durata di un passo** | 250 ms | 100–32000 ms | per quanto tempo *Passo su* / *Passo giù* e `move_step` muovono la tenda |

**Come interagiscono le impostazioni:**
- *Calibra* e *Impara i tempi di corsa* scrivono i tempi misurati in *Tempo di salita/discesa*. Sono visibili alla successiva apertura delle impostazioni.
- *Calibra* attiva sempre *Stima la posizione*.
- L'apprendimento attiva la stima solo se le impostazioni non sono state salvate con *Stima la posizione* disattivato. In tal caso, attivarla manualmente.
- Con *Impara i tempi di corsa* attivato, un tempo inserito manualmente viene sostituito dal successivo tempo misurato. Disattivare l'apprendimento per mantenere i propri tempi.

## Dimmer

| Impostazione | Predefinito | Intervallo | Significato |
|---|---|---|---|
| **Tempo di regolazione completo** | 3400 ms | 500–32000 ms | millisecondi per passare da 0 % a 100 %, usati per raggiungere una luminosità richiesta. Vedere [Luci e dimmer](it-Luci-e-dimmer#dimmer) |
