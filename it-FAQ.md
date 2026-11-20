[English](FAQ) · [Deutsch](de-FAQ) · [Français](fr-FAQ) · **Italiano** <!-- languages -->

# FAQ

## Servono il cloud o l'app Feller?

No. Tutto avviene in locale, tra Home Assistant e gli zApp. L'app Feller zeptrion continua a funzionare in parallelo.

## Quanto sono rapidi gli aggiornamenti?

Una pressione di tasto o un cambio di stato compare in una frazione di secondo: lo zApp trasmette ogni modifica. Come rete di sicurezza, l'integrazione legge inoltre gli stati ogni 5 minuti (ogni 30 secondi per gli zApp senza connessione WebSocket).

## Perché la mia tenda non mostra alcuna posizione?

Lo zApp indica solo *motore in funzione* o *fermo*. La posizione viene stimata dai tempi di corsa. Premere una volta **Calibra**, vedere [Tapparelle](it-Tapparelle#stima-della-posizione).

## Perché la mia tenda è prima salita quando ho richiamato una scena?

È il modo in cui lo zApp riproduce le scene delle tende: va al finecorsa da cui la scena è stata salvata, poi torna indietro. Vedere [Scene sulle tende](it-Scene#scene-sulle-tende).

## Posso muovere una tenda da Home Assistant mentre qualcuno usa il tasto a parete?

Sì. Vince l'ultimo comando, come con due tasti a parete. Home Assistant segue ciò che fa il motore.

## Posso usare i tasti per qualcos'altro in Home Assistant?

Sì, ogni tasto e ogni tasto Smart ha un'entità evento. Il tasto continua a svolgere la sua funzione nello zApp. Vedere [Tasti, eventi e LED](it-Tasti-eventi-e-LED).

## Un tasto Smart programmato ha bisogno di Home Assistant?

No. Una volta programmato, invia i suoi comandi direttamente agli zApp. Vedere [Tasti Smart](it-Smartbutton).

## Perché Home Assistant non può leggere la luminosità del dimmer?

Lo zApp indica un dimmer solo come acceso o spento. Home Assistant ricorda la luminosità che ha impostato. Vedere [Luci e dimmer](it-Luci-e-dimmer#dimmer).

## I miei dati vengono inviati da qualche parte?

No. Dal download della diagnostica, che si crea personalmente per una segnalazione di errore, vengono rimossi host, numero di serie, indirizzo MAC e nomi.

## Quali zApp sono supportati?

Vedere [Hardware supportato](it-Home#hardware-supportato). L'hardware non testato è benvenuto: segnalare come funziona.
