<!-- languages --> [English](Troubleshooting) · **Deutsch** · [Français](fr-Depannage) · [Italiano](it-Risoluzione-dei-problemi)

# Fehlerbehebung

## Ein zApp wird nicht erkannt

- Die Erkennung verwendet mDNS, das nicht immer über WLAN-Netze, VLANs oder Gästenetze hinweg funktioniert. Fügen Sie das zApp manuell über seine IP-Adresse hinzu (siehe [Einrichtung](de-Einrichtung#ein-zapp-hinzufügen)).
- Die IP-Adresse finden Sie in der Client-Liste Ihres Routers; zApps heissen meist `zapp-` gefolgt von ihrer Seriennummer.
- Geben Sie jedem zApp eine feste IP-Adresse (DHCP-Reservierung).

## *Unter dieser Adresse konnte keine Verbindung zu einem zeptrionAir-Gerät hergestellt werden*

- Prüfen Sie, ob Home Assistant und das zApp im selben Netzwerk sind oder ob Ihre Firewall HTTP (Port 80) von Home Assistant zum zApp erlaubt.
- Öffnen Sie `http://<address>/zrap/id` in einem Browser im selben Netzwerk: Ein zApp antwortet mit einem kurzen XML-Dokument.
- Antwortet das zApp überhaupt nicht, unterbrechen Sie kurz seine Stromversorgung (Sicherungsautomat). Es kann nicht aus der Ferne neu gestartet werden.

## Entitäten sind nicht verfügbar

Die Integration hält eine Live-Verbindung zu jedem zApp. Bricht sie ab, bleiben die Entitäten **60 Sekunden** lang verfügbar und erholen sich von selbst, wenn das zApp wieder da ist. Erst nach einem längeren Unterbruch werden sie nicht verfügbar.

- Prüfen Sie das WLAN-Signal des zApp (den Sensor *WLAN-Signal*, siehe unten) und die Zähler *Kurze Unterbrüche* / *Lange Unterbrüche*.
- Drücken Sie **Neu verbinden** (siehe unten).
- Hat sich die Adresse des zApp geändert, siehe [Adresse ändern](de-Einrichtung#adresse-ändern).

## Neu verbinden

Die Taste **Neu verbinden** am zApp-Gerät lädt dieses zApp in Home Assistant neu: neue Verbindung, frische Zustände, dieselben Entitäten. Sie bleibt bedienbar, während das zApp nicht verfügbar ist. Sie startet das zApp selbst nicht neu.

## Diagnosesensoren

Diese Sensoren sind standardmässig deaktiviert; aktivieren Sie sie auf der Geräteseite des zApp (siehe [Einrichtung](de-Einrichtung#geräte-und-entitäten)).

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
| Zustand *unbekannt* | Die Richtung einer Fahrt konnte nicht bestimmt werden (z. B. eine Szene oder eine Smart-Taste an einem anderen zApp, während die Store nicht in einer Endlage stand). Öffnen oder schliessen Sie die Store einmal ganz. |
| Keine Position, *Position setzen* fehlt | Die Positionsschätzung ist ausgeschaltet. [Kalibrieren](de-Storen#1-kalibrieren-empfohlen) Sie die Store. |
| *Die aktuelle Position ist unbekannt* | Öffnen oder schliessen Sie die Store einmal ganz und setzen Sie dann die Position erneut. |
| Position driftet | Kalibrieren Sie erneut. Jede volle Fahrt bis zu einer Endlage korrigiert die Position. |
| *…: Die Sequenz wurde unterbrochen. Nichts wurde geändert.* | Die Store wurde während der Kalibrierung gestoppt oder umgekehrt, oder sie ist nicht losgefahren. Starten Sie erneut und lassen Sie sie drei volle Fahrten lang in Ruhe. |
| *… führt bereits eine Kalibrierung oder Szenen-Sequenz aus* | Warten Sie, bis die laufende Kalibrierung oder das Speichern der Szene abgeschlossen ist. |

## Dimmer

Helligkeit zu hoch oder zu tief: Passen Sie *Gesamte Dimmzeit* an (siehe [Optionen](de-Optionen#dimmer)). An der Wand geänderte Helligkeit wird nicht erkannt (siehe [Lichter und Dimmer](de-Lichter-und-Dimmer#dimmer)).

## Debug-Protokollierung

Fügen Sie dies in `configuration.yaml` ein und starten Sie neu, oder aktivieren Sie die Debug-Protokollierung auf der Seite der Integration (**⋮ → Debug-Protokollierung aktivieren**):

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

[Eröffnen Sie ein Issue](https://github.com/diaznet/ha-zeptrionair/issues) mit:

1. Ihren Versionen von Home Assistant und der Integration;
2. einem **Diagnose-Download**: Geräteseite des zApp → **⋮ → Diagnosedaten herunterladen**. Host, Seriennummer, MAC-Adresse, Namen und Gruppen sind daraus entfernt;
3. wenn möglich einem Debug-Protokoll des Problems.
