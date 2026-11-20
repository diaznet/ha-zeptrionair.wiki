<!-- languages --> [English](Slats) · [Deutsch](de-Lamellen) · [Français](fr-Lamelles) · **Italiano**

# Lamelle

Le tende a lamelle orientano le lamelle prima di iniziare a muoversi: la prima parte di ogni corsa dopo un cambio di direzione orienta le lamelle, poi la tenda si sposta. Con un *Tempo di orientamento lamelle*, l'integrazione fornisce alla tenda i comandi di **orientamento**: apri lamelle, chiudi lamelle, ferma e imposta la posizione delle lamelle (0 % chiuse, 100 % aperte).

## Configurazione

1. Determinare il tempo di orientamento: con la tenda completamente in alto, premere brevemente *giù* e osservare le lamelle. Il tempo di orientamento è il tempo necessario alle lamelle per orientarsi completamente, di solito tra 1 e 2 secondi. Per determinarlo si può anche usare il pulsante *Passo giù* con diversi valori di *Durata di un passo*.
2. Inserirlo come **Tempo di orientamento lamelle** nelle [opzioni](it-Opzioni#tende) della tenda. 0 significa "nessuna lamella" (il valore predefinito).
3. Calibrare di nuovo la tenda (vedere [Tapparelle](it-Tapparelle#1-calibrare-consigliato)), in modo che i tempi di corsa non includano l'orientamento.

## Comportamento

- L'orientamento ruota solo le lamelle. La posizione della tenda rimane invariata.
- Dopo una corsa verso l'alto, le lamelle sono aperte (100 %). Dopo una corsa verso il basso, sono chiuse (0 %).
- Se l'angolo è sconosciuto, l'integrazione presume che le lamelle si trovino sul lato opposto rispetto all'obiettivo. *Apri lamelle* e *chiudi lamelle* terminano quindi sempre completamente aperte o completamente chiuse, e da quel momento l'angolo è noto.
- Imposta posizione tiene conto dell'orientamento: una corsa che cambia direzione orienta prima le lamelle, poi si sposta.

## Senza tempo di orientamento

Usare i pulsanti *Passo su* / *Passo giù* o l'azione [`zeptrionair.move_step`](it-Azioni#muovi-la-tenda-di-un-passo) per orientare le lamelle con una breve corsa del motore.
