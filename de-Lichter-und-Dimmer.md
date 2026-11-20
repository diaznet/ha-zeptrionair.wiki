<!-- languages --> [English](Lights-and-dimmers) · **Deutsch** · [Français](fr-Lumieres-et-variateurs) · [Italiano](it-Luci-e-dimmer)

# Lichter und Dimmer

## Ein/Aus-Lichter

Jeder Ein/Aus-Kanal ist eine Licht-Entität. Schalten Sie es in Home Assistant oder an der Wand, wird der Zustand innerhalb von Sekundenbruchteilen aktualisiert.

## Dimmer

> **Experimentell:** Dimmer wurden noch nicht auf echter Hardware getestet. Rückmeldungen von Dimmer-Besitzern sind willkommen: Bitte [eröffnen Sie ein Issue](https://github.com/diaznet/ha-zeptrionair/issues).

Dimmer-Kanäle sind Lichter mit einer Helligkeit. Das zApp hat keinen Befehl «Helligkeit setzen» und meldet einen Dimmer nur als *ein* oder *aus*, unabhängig von seiner Helligkeit. Deshalb arbeitet die Integration so:

- **Die Helligkeit wird von Home Assistant verfolgt.** Es merkt sich die Helligkeit, die es gesetzt hat, auch über Neustarts hinweg.
- **Eine gewünschte Helligkeit wird durch Dimmen während einer berechneten Zeit erreicht:** von der bekannten Helligkeit aus, wenn das Licht eingeschaltet ist, oder durch Einschalten (100 %) und Herunterdimmen, wenn es ausgeschaltet ist.
- **Änderungen an der Wand** werden nur als ein/aus erkannt. Nach dem Dimmen an der Wand ist die angezeigte Helligkeit die zuletzt in Home Assistant gesetzte.

Die berechnete Zeit ergibt sich aus der Einstellung *Gesamte Dimmzeit*: die Millisekunden, die ein Dimmer von 0 % bis 100 % braucht (Standard 3400). Fallen die Helligkeiten zu hell oder zu dunkel aus, passen Sie sie in den [Optionen](de-Optionen#dimmer) an.

## Szenen und Namen

Lichter haben wie Storen 4 Szenen. Siehe [Szenen](de-Szenen). Ihre Namen können mit [`zeptrionair.write_name`](de-Aktionen#name-ins-zapp-schreiben) ins zApp geschrieben werden.
