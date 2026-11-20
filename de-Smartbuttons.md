<!-- languages --> [English](Smartbuttons) · **Deutsch** · [Français](fr-Smartbuttons) · [Italiano](it-Smartbutton)

# Smart-Tasten

Eine **Smart-Taste** ist eine Taste auf einer Smartfront, die beim Drücken HTTP-Anfragen an andere zApps (oder andere Geräte) sendet. Sie funktioniert direkt zwischen den Geräten, auch wenn Home Assistant nicht läuft. Die Integration kann Smart-Tasten programmieren, wie es die Feller-zeptrion-App tut.

> **Noch nicht auf echter Hardware überprüft.** Die Programmierung folgt der dokumentierten API von Feller und ist gegen ein simuliertes Gerät getestet. Rückmeldungen sind willkommen.

> ⚠️ **Das Programmieren ersetzt das bisherige Programm der Taste.** Das zApp kann das alte Programm nicht zurückgeben, deshalb kann es nicht wiederhergestellt werden. Programmieren Sie nur eine Smart-Taste, die Sie zu überschreiben bereit sind.

Jede Smart-Taste hat ausserdem eine Ereignis-Entität *Smart-Taste N*, sodass Sie sie in Automationen verwenden können, ganz ohne sie zu programmieren. Siehe [Tasten, Ereignisse und LEDs](de-Tasten-Ereignisse-und-LEDs).

## Eine Smart-Taste programmieren

1. Rufen Sie die Aktion [`zeptrionair.program_smartbutton`](de-Aktionen#smart-taste-programmieren) auf (**Entwicklerwerkzeuge → Aktionen** oder ein Skript). Wählen Sie das **zApp** mit der Smart-Taste und listen Sie die Befehle auf.
2. Die Integration prüft zuerst das Programm. Stimmt etwas nicht (unbekannte Entität, ungültiger Befehl, zu lang), bricht sie mit einem Fehler ab, und nichts blinkt.
3. Eine Benachrichtigung meldet *Drücke innerhalb von 60 s die blinkende Smart-Taste an ….* Die Smart-Tasten dieses zApp blinken.
4. Drücken Sie die zu programmierende Smart-Taste.
5. Eine Benachrichtigung bestätigt: *Smart-Taste an … programmiert (N Anfrage(n)).* Wurde nicht rechtzeitig eine Smart-Taste gedrückt, wird nichts geändert.

Das gewählte zApp ist das **zApp-Gerät** (der Hub), nicht ein Kanal-Gerät. Seine Front muss Smart-Tasten unterstützen; andernfalls antwortet die Aktion *Die Front dieses zApp kann keine Smart-Tasten programmieren.*

## Befehle

Jeder Befehl ist ein Licht oder eine Store eines **beliebigen** zApp in Home Assistant, plus was an es gesendet werden soll:

| Befehl | Bewirkt |
|---|---|
| `on`, `off`, `toggle` | ein Licht schalten |
| `open`, `close`, `stop` | eine Store bewegen oder stoppen |
| `recall_s1` … `recall_s4` | eine Szene abrufen |
| `dim_up`, `dim_down` | einen Dimmer dimmen |
| `move_open`, `move_close` | eine Store in Bewegung setzen |
| `move_open_5000`, `move_close_5000` | eine Store während der angegebenen Millisekunden bewegen |

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef  # das zApp mit der Smart-Taste
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
  wait: 60
```

Um die `device_id` im YAML-Modus zu finden: Wählen Sie das zApp zuerst im UI-Editor und wechseln Sie dann zu YAML.

## Rohe Anfragen

Für andere Geräte fügen Sie `requests` im Feller-Format hinzu. Jede Anfrage hat die Felder `req` (Methode), `loc` (Host), `pth` (Pfad) und optional `bdy` (Body), `typ` (Inhaltstyp), `hdr` (Header) und `prt` (Port):

```yaml
  requests:
    - req: GET
      loc: 192.168.1.20
      pth: /api/scene/1
```

## Grössenbeschränkung

Ein zApp akzeptiert höchstens **730 Bytes** pro Smart-Tasten-Programm. Etwa 150 Bytes sind fest. Jeder Befehl für ein zApp, das noch nicht im Programm ist, fügt etwa 50 Bytes hinzu, und jeder weitere Befehl für dasselbe zApp etwa 25 Bytes. Es passen also ungefähr 10 Befehle für 10 verschiedene zApps oder etwa 20 für Kanäle desselben zApp. Die Integration prüft die Grösse, bevor etwas blinkt: *Das Programm ist N Bytes gross; das zApp akzeptiert höchstens 730. Verwende weniger Befehle.*
