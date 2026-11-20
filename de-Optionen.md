<!-- languages --> [English](Options) · **Deutsch** · [Français](fr-Options) · [Italiano](it-Opzioni)

# Optionen

Storen und Dimmer haben Einstellungen pro Kanal: **Einstellungen → Geräte & Dienste → Feller zeptrionAir → Konfigurieren** beim Eintrag des zApp, dann den Kanal wählen. Änderungen gelten sofort, ohne Neuladen.

Ein/Aus-Lichter haben keine Einstellungen. Ein zApp ohne Storen oder Dimmer antwortet *Dieses Gerät hat keine Storen oder Dimmer zum Einstellen.*

## Storen

| Einstellung | Standard | Bereich | Bedeutung |
|---|---|---|---|
| **Position schätzen** | aus, ein, sobald beide Zeiten gemessen sind | ein/aus | eine geschätzte Position anzeigen und *Position setzen* erlauben. Siehe [Storen](de-Storen#positionsschätzung) |
| **Laufzeiten lernen** | ein | ein/aus | die Laufzeiten aus vollen Fahrten zwischen den Endlagen messen, die niemand gestoppt hat |
| **Laufzeit nach oben** | 30 s | 1–300 s | Sekunden von ganz geschlossen bis ganz offen |
| **Laufzeit nach unten** | 30 s | 1–300 s | Sekunden von ganz offen bis ganz geschlossen |
| **Lamellen-Wendezeit** | 0 s (keine Lamellen) | 0–10 s | Sekunden, welche die Lamellen einer Lamellenstore zum vollständigen Wenden brauchen. Siehe [Lamellen](de-Lamellen) |
| **Schrittdauer** | 250 ms | 100–32000 ms | wie lange *Schritt hoch* / *Schritt runter* und `move_step` die Store bewegen |

**Wie die Einstellungen zusammenwirken:**
- *Kalibrieren* und *Laufzeiten lernen* schreiben die gemessenen Zeiten in *Laufzeit nach oben/unten*. Sie sehen sie beim nächsten Öffnen der Einstellungen.
- *Kalibrieren* schaltet *Position schätzen* immer ein.
- Das Lernen schaltet die Schätzung nur ein, wenn Sie die Einstellungen nicht mit ausgeschaltetem *Position schätzen* gespeichert haben. Falls doch, schalten Sie sie selbst ein.
- Mit eingeschaltetem *Laufzeiten lernen* wird eine von Ihnen eingegebene Zeit durch die nächste gemessene ersetzt. Schalten Sie das Lernen aus, um Ihre eigenen Zeiten zu behalten.

## Dimmer

| Einstellung | Standard | Bereich | Bedeutung |
|---|---|---|---|
| **Gesamte Dimmzeit** | 3400 ms | 500–32000 ms | Millisekunden, um von 0 % auf 100 % zu dimmen, verwendet zum Erreichen einer gewünschten Helligkeit. Siehe [Lichter und Dimmer](de-Lichter-und-Dimmer#dimmer) |
