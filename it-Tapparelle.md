<!-- languages --> [English](Covers) · [Deutsch](de-Storen) · [Français](fr-Stores) · **Italiano**

# Tapparelle

Le tende a lamelle, le tapparelle e le tende da sole sono entità tenda (cover) con **apri**, **chiudi** e **ferma**. Mostrano *in apertura* e *in chiusura* in tempo reale, anche quando vengono mosse a parete.

## Cosa indica lo zApp

Uno zApp indica una tenda solo come **motore in funzione** o **motore fermo**, mai una posizione o una direzione. Tutto il resto viene ricavato dall'integrazione:

- **La direzione** deriva dal comando inviato da Home Assistant, oppure dal tasto a parete premuto (l'integrazione conosce la disposizione dei tasti dello Smartfront).
- **Aperta o chiusa** deriva dai finecorsa (vedere sotto).
- **La posizione** deriva dai tempi di corsa (vedere [Stima della posizione](#stima-della-posizione)).

## Aperta e chiusa senza alcuna configurazione

Lo zApp spegne il motore quando la tenda raggiunge un finecorsa. Una corsa che nessuno ha fermato (nessun comando di arresto, nessuna pressione di tasto, nessun passo, nessuna scena) è quindi terminata a un finecorsa:

- una corsa verso l'alto che nessuno ha fermato mostra **aperta**;
- una corsa verso il basso che nessuno ha fermato mostra **chiusa**;
- una corsa fermata a metà mostra **aperta** (parzialmente aperta).

Una tenda a un finecorsa può solo allontanarsene. Una corsa avviata altrove, ad esempio da un tasto Smart su un altro zApp, ha quindi comunque una direzione nota se la tenda si trovava a un finecorsa. Altrimenti la direzione è sconosciuta e lo stato diventa *sconosciuto* fino alla corsa completa successiva.

**I tasti a parete che muovono solo finché sono tenuti premuti** sono supportati: il rilascio del tasto vale come arresto della tenda.

## Stima della posizione

Con la stima della posizione attivata, la tenda mostra una posizione (0 % chiusa, 100 % aperta) e accetta **imposta posizione**. La posizione viene calcolata dalla durata di funzionamento del motore e dai due tempi di corsa: da completamente chiusa a completamente aperta (*salita*) e ritorno (*discesa*). Ogni corsa che raggiunge un finecorsa riporta la posizione esattamente a 0 % o 100 %.

Esistono tre modi per ottenere i tempi di corsa:

### 1. Calibrare (consigliato)

Premere il pulsante **Calibra** della tenda, oppure chiamare l'azione [`zeptrionair.calibrate`](it-Azioni#calibra-la-tenda). La tenda quindi:

1. sale completamente;
2. scende completamente (misura la *discesa*);
3. sale completamente (misura la *salita*);
4. torna dove si trovava, se la sua posizione era nota.

Una notifica mostra il risultato, ad esempio *Tenda ufficio calibrata: tempo di salita 36.4 s, di discesa 35.3 s.* La stima della posizione si attiva. La calibrazione dura circa tre corse complete. **Non fermare la tenda nel frattempo:** fermarla o invertirla interrompe la calibrazione senza modificare nulla.

### 2. Imparare i tempi di corsa (attivo per impostazione predefinita)

Con *Impara i tempi di corsa* attivato, ogni corsa completa da un finecorsa all'altro che nessuno ha fermato aggiorna il tempo di quella direzione. La stima della posizione si attiva da sola quando entrambi i tempi sono noti, a meno che le impostazioni della tenda non siano state salvate con *Stima la posizione* disattivato. Basta aprire e chiudere completamente la tenda una volta ciascuno.

### 3. Inserirli manualmente

Misurare con un cronometro una corsa completa in ciascuna direzione, inserire entrambi i tempi nelle [opzioni](it-Opzioni#tende) e attivare *Stima la posizione*. Per mantenere i propri tempi, disattivare *Impara i tempi di corsa*: altrimenti la corsa completa successiva li sostituisce con quelli misurati.

## Imposta posizione

Con una posizione nota, **imposta posizione** porta la tenda in quel punto e la ferma. Impostare 0 % o 100 % semplicemente la chiude o la apre, così la tenda si ferma esattamente al finecorsa.

Se la posizione è sconosciuta (ad esempio subito dopo la configurazione), Home Assistant risponde *La posizione attuale è sconosciuta. Apri o chiudi prima completamente la tenda.* Aprirla o chiuderla una volta e riprovare.

## Pulsanti passo

*Passo su* e *Passo giù* muovono la tenda per un breve tempo (l'opzione *Durata di un passo*, predefinita 250 ms). Usarli per regolazioni fini o per orientare le lamelle delle tende a lamelle senza un [tempo di orientamento](it-Lamelle). L'azione [`zeptrionair.move_step`](it-Azioni#muovi-la-tenda-di-un-passo) fa lo stesso con qualsiasi durata.

## Precisione

Con tempi calibrati la stima è precisa entro pochi punti percentuali. Si discosta quando la tenda viene mossa da qualcosa che l'integrazione non sa interpretare. Ogni corsa completa fino a un finecorsa la corregge.

## Pagine correlate

- [Lamelle](it-Lamelle): comandi di orientamento per le tende a lamelle.
- [Scene](it-Scene): come funzionano e vengono seguite le scene sulle tende.
- [Opzioni](it-Opzioni#tende): tutte le impostazioni delle tende.
