<!-- languages --> [English](Installation) · **Deutsch** · [Français](fr-Installation) · [Italiano](it-Installazione)

# Installation

Erfordert Home Assistant **2025.2** oder neuer.

## Marketplace oder HACS (empfohlen)

Die Integration ist in den Standard-Repositories von HACS enthalten.

1. Öffnen Sie **Einstellungen → Marketplace** (Home Assistant 2026.11 und neuer) oder **HACS** (ältere Versionen).
2. Suchen Sie nach **Feller zeptrionAir** und laden Sie es herunter.
3. Starten Sie Home Assistant neu.
4. Fahren Sie mit der [Einrichtung](de-Einrichtung) fort.

Falls die Suche nichts findet, fügen Sie es als benutzerdefiniertes Repository hinzu: Menü **⋮ → Benutzerdefinierte Repositories**, geben Sie `https://github.com/diaznet/ha-zeptrionair` ein, wählen Sie den Typ **Integration** und fahren Sie dann mit Schritt 2 fort.

## Manuelle Installation

1. Laden Sie `zeptrionair.zip` aus dem [neusten Release](https://github.com/diaznet/ha-zeptrionair/releases/latest) herunter.
2. Entpacken Sie es nach `config/custom_components/zeptrionair/`, sodass `manifest.json` in diesem Ordner liegt.
3. Starten Sie Home Assistant neu.

## Aktualisieren

- **Marketplace / HACS:** Ein Update erscheint unter **Einstellungen → Aktualisierungen**. Installieren Sie es und starten Sie Home Assistant neu.
- **Manuell:** Ersetzen Sie den Ordner `custom_components/zeptrionair` durch das neue Release und starten Sie neu.

Lesen Sie vor dem Aktualisieren das [Changelog](https://github.com/diaznet/ha-zeptrionair/blob/main/CHANGELOG.md). Ihre Einstellungen, gelernten Laufzeiten und gemerkten Szenen bleiben erhalten.

## Entfernen

1. **Einstellungen → Geräte & Dienste → Feller zeptrionAir**: Löschen Sie jeden zApp-Eintrag.
2. Entfernen Sie die Integration im Marketplace / in HACS oder löschen Sie `custom_components/zeptrionair`.
3. Starten Sie Home Assistant neu.

Die zApps funktionieren weiter wie bisher: Ihre Szenen, Namen und Smart-Tasten-Programme sind auf den Geräten selbst gespeichert.
