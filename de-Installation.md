[English](Installation) · **Deutsch** · [Français](fr-Installation) · [Italiano](it-Installazione) <!-- languages -->

# Installation

Erfordert Home Assistant **2025.2** oder neuer.

## Marketplace oder HACS (empfohlen)

Die Integration ist in den Standard-Repositories von HACS enthalten.

1. Öffne **Einstellungen → Marketplace** (Home Assistant 2026.11 und neuer) oder **HACS** (ältere Versionen).
2. Suche nach **Feller zeptrionAir** und lade es herunter.
3. Starte Home Assistant neu.
4. Fahre mit der [Einrichtung](de-Einrichtung) fort.

Falls die Suche nichts findet, füge es als benutzerdefiniertes Repository hinzu: Menü **⋮ → Benutzerdefinierte Repositories**, gib `https://github.com/diaznet/ha-zeptrionair` ein, wähle den Typ **Integration** und fahre dann mit Schritt 2 fort.

## Manuelle Installation

1. Lade `zeptrionair.zip` aus dem [neusten Release](https://github.com/diaznet/ha-zeptrionair/releases/latest) herunter.
2. Entpacke es nach `config/custom_components/zeptrionair/`, sodass `manifest.json` in diesem Ordner liegt.
3. Starte Home Assistant neu.

## Aktualisieren

- **Marketplace / HACS:** Ein Update erscheint unter **Einstellungen → Aktualisierungen**. Installiere es und starte Home Assistant neu.
- **Manuell:** Ersetze den Ordner `custom_components/zeptrionair` durch das neue Release und starte neu.

Lies vor dem Aktualisieren das [Changelog](https://github.com/diaznet/ha-zeptrionair/blob/main/CHANGELOG.md). Deine Einstellungen, gelernten Laufzeiten und gemerkten Szenen bleiben erhalten.

## Entfernen

1. **Einstellungen → Geräte & Dienste → Feller zeptrionAir**: Lösche jeden zApp-Eintrag.
2. Entferne die Integration im Marketplace / in HACS oder lösche `custom_components/zeptrionair`.
3. Starte Home Assistant neu.

Die zApps funktionieren weiter wie bisher: ihre Szenen, Namen und Smart-Tasten-Programme sind auf den Geräten selbst gespeichert.
