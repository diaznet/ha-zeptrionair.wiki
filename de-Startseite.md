<!-- languages --> [English](Home) · **Deutsch** · [Français](fr-Accueil) · [Italiano](it-Home)

# Feller zeptrionAir für Home Assistant

Eine benutzerdefinierte Integration für die WLAN-Schalter **Feller zeptrionAir** (zApp 3340-2-x und 3340-4-x). Sie arbeitet vollständig lokal: keine Cloud, kein Konto. Tastendrücke an den Wandschaltern erscheinen in Home Assistant innerhalb von Sekundenbruchteilen, weil das zApp jede Änderung von sich aus meldet.

**Was Sie erhalten:**
- **Lichter:** Ein/Aus-Kanäle und Dimmer (experimentell).
- **Storen:** Lamellenstoren, Rollstoren und Markisen. *Offen/geschlossen* wird ohne jede Einrichtung anhand der Endlagen erkannt. Die Position wird aus den Laufzeiten geschätzt, welche die Integration für Sie misst. Lamellenstoren erhalten Lamellensteuerungen.
- **Szenen:** die 4 Szenen jedes Kanals abrufen und speichern. An der Wand abgerufene Szenen werden mitverfolgt.
- **Tasten:** ein Ereignis für jede Smartfront-Taste und jede Smart-Taste, für Ihre Automationen.
- **Smart-Tasten:** programmieren Sie sie aus Home Assistant. Danach funktionieren sie ohne Home Assistant.
- **Smartfront-LEDs:** verwenden Sie die LED hinter jeder Taste als kleine Statusanzeige.

## Dokumentation

| Seite | Lesen Sie sie, um … |
|---|---|
| [Installation](de-Installation) | die Integration zu installieren, zu aktualisieren oder zu entfernen |
| [Einrichtung](de-Einrichtung) | Ihre zApps hinzuzufügen und die erhaltenen Geräte und Entitäten zu verstehen |
| [Lichter und Dimmer](de-Lichter-und-Dimmer) | Ein/Aus-Lichter und Dimmer zu steuern |
| [Storen](de-Storen) | offen/geschlossen und Positionen für Lamellenstoren, Rollstoren und Markisen zu erhalten |
| [Lamellen](de-Lamellen) | die Lamellen einer Lamellenstore zu wenden |
| [Szenen](de-Szenen) | die im zApp gespeicherten Szenen zu speichern und abzurufen |
| [Tasten, Ereignisse und LEDs](de-Tasten-Ereignisse-und-LEDs) | auf Tastendrücke zu reagieren und die Smartfront-LEDs zu nutzen |
| [Smart-Tasten](de-Smartbuttons) | eine Smart-Taste aus Home Assistant zu programmieren |
| [Aktionen](de-Aktionen) | jede Aktion und ihre Felder nachzuschlagen |
| [Automationsbeispiele](de-Automationsbeispiele) | fertige Automationen zu kopieren |
| [Optionen](de-Optionen) | jede Einstellung und ihren Standardwert nachzuschlagen |
| [Fehlerbehebung](de-Fehlerbehebung) | Probleme mit der Erkennung, der Verbindung oder den Storen zu beheben |
| [FAQ](de-FAQ) | schnelle Antworten zu finden |

## Unterstützte Hardware

| Hardware | Status |
|---|---|
| 3340-2-B, Firmware 01.08.28: Ein/Aus-Lichter, Lamellenstoren und Rollstoren, Smartfront | auf echten Geräten getestet |
| 3340-2-A, 3340-4-A/B, Dimmer, Markisen, Sensorfronten, Firmware vor 01.08 | sollte funktionieren, **ungetestet** |

Haben Sie ungetestete Hardware? Bitte [eröffnen Sie ein Issue](https://github.com/diaznet/ha-zeptrionair/issues) und hängen Sie einen Diagnose-Download an (siehe [Fehlerbehebung](de-Fehlerbehebung#ein-problem-melden)).

Erfordert Home Assistant **2025.2** oder neuer. Nicht mit der Feller AG verbunden und nicht von ihr unterstützt.
