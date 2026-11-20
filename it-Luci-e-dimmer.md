[English](Lights-and-dimmers) · [Deutsch](de-Lichter-und-Dimmer) · [Français](fr-Lumieres-et-variateurs) · **Italiano** <!-- languages -->

# Luci e dimmer

## Luci on/off

Ogni canale on/off è un'entità luce. Accenderla o spegnerla in Home Assistant o a parete aggiorna lo stato in una frazione di secondo.

## Dimmer

> **Sperimentale:** i dimmer non sono ancora stati testati su hardware reale. I riscontri dei proprietari di dimmer sono benvenuti: [aprire una segnalazione](https://github.com/diaznet/ha-zeptrionair/issues).

I canali dimmer sono luci con una luminosità. Lo zApp non dispone di un comando "imposta luminosità" e indica un dimmer solo come *acceso* o *spento*, qualunque sia la sua luminosità. L'integrazione funziona quindi così:

- **La luminosità viene seguita da Home Assistant.** Home Assistant ricorda la luminosità impostata, anche dopo un riavvio.
- **Una luminosità richiesta viene raggiunta regolando per un tempo calcolato:** a partire dalla luminosità nota quando la luce è accesa, oppure accendendo (100 %) e abbassando la luminosità quando è spenta.
- **Le modifiche fatte a parete** vengono rilevate solo come acceso/spento. Dopo una regolazione a parete, la luminosità mostrata è l'ultima impostata in Home Assistant.

Il tempo calcolato deriva dall'impostazione *Tempo di regolazione completo*: i millisecondi necessari a un dimmer per passare da 0 % a 100 % (predefinito 3400). Se le luminosità risultano troppo chiare o troppo scure, regolarla nelle [opzioni](it-Opzioni#dimmer).

## Scene e nomi

Le luci hanno 4 scene come le tende. Vedere [Scene](it-Scene). I loro nomi possono essere scritti nello zApp con [`zeptrionair.write_name`](it-Azioni#scrivi-il-nome-nello-zapp).
