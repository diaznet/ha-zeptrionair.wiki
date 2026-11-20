[English](Troubleshooting) · **Deutsch** · [Français](fr-Depannage) · [Italiano](it-Risoluzione-dei-problemi) <!-- languages -->

# Fehlerbehebung

## Ein zApp wird nicht erkannt

- Die Erkennung verwendet mDNS, das nicht immer über WLAN-Netze, VLANs oder Gästenetze hinweg funktioniert. Füge das zApp manuell über seine IP-Adresse hinzu (siehe [Einrichtung](de-Einrichtung#ein-zapp-hinzufügen)).
- Die IP-Adresse findest du in der Client-Liste deines Routers; zApps heissen meist `zapp-` gefolgt von ihrer Seriennummer.
- Gib jedem zApp eine feste IP-Adresse (DHCP-Reservierung).

## *Unter dieser Adresse konnte keine Verbindung zu einem zeptrionAir-Gerät hergestellt werden*

- Prüfe, ob Home Assistant und das zApp im selben Netzwerk sind oder ob deine Firewall HTTP (Port 80) von Home Assistant zum zApp erlaubt.
- Öffne `http://<address>/zrap/id` in einem Browser im selben Netzwerk: Ein zApp antwortet mit einem kurzen XML-Dokument.
- Antwortet das zApp überhaupt nicht, unterbrich kurz seine Stromversorgung (Sicherungsautomat). Es kann nicht aus der Ferne neu gestartet werden.

## Entitäten sind nicht verfügbar

Die Integration hält eine Live-Verbindung zu jedem zApp. Bricht sie ab, bleiben die Entitäten **60 Sekunden** lang verfügbar und erholen sich von selbst, wenn das zApp wieder da ist. Erst nach einem längeren Unterbruch werden sie nicht verfügbar.

- Prüfe das WLAN-Signal des zApp (den Sensor *WLAN-Signal*, siehe unten) und die Zähler *Kurze Unterbrüche* / *Lange Unterbrüche*.
- Drücke **Neu verbinden** (siehe unten).
- Hat sich die Adresse des zApp geändert, siehe [Adresse ändern](de-Einrichtung#adresse-ändern).

## Neu verbinden

Die Taste **Neu verbinden** am zApp-Gerät lädt dieses zApp in Home Assistant neu: neue Verbindung, frische Zustände, dieselben Entitäten. Die Taste bleibt bedienbar, während das zApp nicht verfügbar ist. Das zApp selbst startet sie nicht neu.

## Diagnosesensoren

Diese Sensoren sind standardmässig deaktiviert; aktiviere sie auf der Geräteseite des zApp (siehe [Einrichtung](de-Einrichtung#geräte-und-entitäten)).

| Sensor | Bedeutung |
|---|---|
| *WLAN-Signal* | Signalstärke in dBm |
| *Gerätetemperatur* | Temperatur im Innern des zApp |
| *Verbindungen* | wie oft die Live-Verbindung hergestellt wurde, seit das zApp geladen wurde (Start von Home Assistant, Neuladen oder *Neu verbinden*) |
| *Kurze Unterbrüche* | Verbindungsabbrüche, die sich innerhalb von 60 s erholt haben (die Entitäten blieben verfügbar) |
| *Lange Unterbrüche* | Verbindungsabbrüche, die länger dauerten |

Viele kurze Unterbrüche deuten auf ein schwaches WLAN-Signal hin.

## Storen

| Symptom | Ursache und Lösung |
|---|---|
| Zustand *unbekannt* | Die Richtung einer Fahrt konnte nicht bestimmt werden (z. B. eine Szene oder eine Smart-Taste an einem anderen zApp, während die Store nicht in einer Endlage stand). Öffne oder schliesse die Store einmal ganz. |
| Keine Position, *Position setzen* fehlt | Die Positionsschätzung ist ausgeschaltet. [Kalibriere](de-Storen#1-kalibrieren-empfohlen) die Store. |
| *Die aktuelle Position ist unbekannt* | Öffne oder schliesse die Store einmal ganz und setze dann die Position erneut. |
| Position driftet | Kalibriere erneut. Jede volle Fahrt bis zu einer Endlage korrigiert die Position. |
| *…: Die Sequenz wurde unterbrochen. Nichts wurde geändert.* | Die Store wurde während der Kalibrierung gestoppt oder umgekehrt, oder sie ist nicht losgefahren. Starte erneut und lass sie drei volle Fahrten lang in Ruhe. |
| *… führt bereits eine Kalibrierung oder Szenen-Sequenz aus* | Warte, bis die laufende Kalibrierung oder das Speichern der Szene abgeschlossen ist. |

## Dimmer

Helligkeit zu hoch oder zu tief: Passe *Gesamte Dimmzeit* an (siehe [Optionen](de-Optionen#dimmer)). An der Wand geänderte Helligkeit wird nicht erkannt (siehe [Lichter und Dimmer](de-Lichter-und-Dimmer#dimmer)).

## Debug-Protokollierung

Füge dies in `configuration.yaml` ein und starte neu, oder aktiviere die Debug-Protokollierung auf der Seite der Integration (**⋮ → Debug-Protokollierung aktivieren**):

```yaml
logger:
  logs:
    custom_components.zeptrionair: debug
    zeptrionair_api: debug
```

## Ein zApp ohne Home Assistant testen

Die Bibliothek [zeptrionair-api](https://github.com/diaznet/zeptrionair-api) enthält ein Kommandozeilenwerkzeug:

```bash
pip install "zeptrionair-api[cli]"
zeptrion info 192.168.1.50    # Gerät, Kanäle, Front
zeptrion watch 192.168.1.50   # Tastendrücke und Kanaländerungen live
```

## Ein Problem melden

[Eröffne ein Issue](https://github.com/diaznet/ha-zeptrionair/issues) mit:

1. deinen Versionen von Home Assistant und der Integration;
2. einem **Diagnose-Download**: Geräteseite des zApp → **⋮ → Diagnosedaten herunterladen**. Host, Seriennummer, MAC-Adresse, Namen und Gruppen sind daraus entfernt;
3. wenn möglich einem Debug-Protokoll des Problems.
