<!-- languages --> [English](FAQ) · **Deutsch** · [Français](fr-FAQ) · [Italiano](it-FAQ)

# FAQ

## Braucht es die Cloud oder die Feller-App?

Nein. Alles läuft lokal zwischen Home Assistant und den zApps. Die Feller-zeptrion-App funktioniert parallel weiter.

## Wie schnell sind Aktualisierungen?

Ein Tastendruck oder eine Zustandsänderung erscheint innerhalb von Sekundenbruchteilen: Das zApp meldet jede Änderung von sich aus. Als Absicherung liest die Integration die Zustände zusätzlich alle 5 Minuten (alle 30 Sekunden bei zApps ohne WebSocket-Verbindung).

## Warum zeigt meine Store keine Position?

Das zApp meldet nur *Motor läuft* oder *steht*. Die Position wird aus den Laufzeiten geschätzt. Drücken Sie einmal **Kalibrieren**, siehe [Storen](de-Storen#positionsschätzung).

## Warum ist meine Lamellenstore beim Abrufen einer Szene zuerst hochgefahren?

So spielt das zApp Storen-Szenen ab: Es fährt zur Endlage, von der aus die Szene gespeichert wurde, und dann zurück. Siehe [Szenen bei Storen](de-Szenen#szenen-bei-storen).

## Kann ich eine Store aus Home Assistant bewegen, während jemand die Wandtaste benutzt?

Ja. Der letzte Befehl gewinnt, wie bei zwei Wandtasten. Home Assistant verfolgt, was der Motor macht.

## Kann ich die Tasten in Home Assistant für etwas anderes verwenden?

Ja, jede Taste und jede Smart-Taste hat eine Ereignis-Entität. Die Taste erfüllt weiterhin ihre Aufgabe im zApp. Siehe [Tasten, Ereignisse und LEDs](de-Tasten-Ereignisse-und-LEDs).

## Braucht eine programmierte Smart-Taste Home Assistant?

Nein. Einmal programmiert, sendet sie ihre Befehle direkt an die zApps. Siehe [Smart-Tasten](de-Smartbuttons).

## Warum kann Home Assistant die Helligkeit des Dimmers nicht auslesen?

Das zApp meldet einen Dimmer nur als ein oder aus. Home Assistant merkt sich die Helligkeit, die es gesetzt hat. Siehe [Lichter und Dimmer](de-Lichter-und-Dimmer#dimmer).

## Werden meine Daten irgendwohin gesendet?

Nein. Aus dem Diagnose-Download, den Sie selbst für einen Fehlerbericht erstellen, sind Host, Seriennummer, MAC-Adresse und Namen entfernt.

## Welche zApps werden unterstützt?

Siehe [Unterstützte Hardware](de-Startseite#unterstützte-hardware). Ungetestete Hardware ist willkommen: Bitte melden Sie, wie sie funktioniert.
