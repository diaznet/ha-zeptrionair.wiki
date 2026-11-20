<!-- languages --> [English](Actions) · **Deutsch** · [Français](fr-Actions) · [Italiano](it-Azioni)

# Aktionen

Alle Aktionen der Integration mit ihren Feldern. Verwenden Sie sie unter **Entwicklerwerkzeuge → Aktionen**, in Skripten und in Automationen. Ziele können Entitäten, Geräte oder Bereiche sein; verwendet werden nur zeptrionAir-Lichter und -Storen.

| Aktion | Ziele | Zusammenfassung |
|---|---|---|
| [`zeptrionair.store_scene`](#szene-speichern) | Lichter, Storen | den aktuellen Zustand als Szene 1-4 speichern |
| [`zeptrionair.recall_scene`](#szene-abrufen) | Lichter, Storen | Szene 1-4 abrufen |
| [`zeptrionair.move_step`](#store-um-einen-schritt-fahren) | Storen | eine Store kurz bewegen |
| [`zeptrionair.calibrate`](#store-kalibrieren) | Storen | die Laufzeiten messen |
| [`zeptrionair.write_name`](#name-ins-zapp-schreiben) | Lichter, Storen | Name und Gruppe ins zApp schreiben |
| [`zeptrionair.program_smartbutton`](#smart-taste-programmieren) | ein zApp | eine Smart-Taste programmieren |

## Szene speichern

`zeptrionair.store_scene` speichert den aktuellen Zustand im zApp als Szene 1-4, wie das Halten einer Szenentaste an der Wand. Der bisherige Inhalt dieser Szene wird ersetzt. Für Lamellenstoren siehe [Szenen von oben speichern](de-Szenen#szenen-von-oben-speichern).

| Feld | Erforderlich | Beschreibung |
|---|---|---|
| `scene` | ja | Szenennummer 1-4 |

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

## Szene abrufen

`zeptrionair.recall_scene` ruft die im zApp gespeicherte Szene 1-4 ab. Siehe [Szenen](de-Szenen).

| Feld | Erforderlich | Beschreibung |
|---|---|---|
| `scene` | ja | Szenennummer 1-4 |

```yaml
action: zeptrionair.recall_scene
target:
  area_id: office
data:
  scene: 2
```

## Store um einen Schritt fahren

`zeptrionair.move_step` bewegt eine Store kurz, zum Beispiel um die Lamellen einer Lamellenstore zu wenden.

| Feld | Erforderlich | Beschreibung |
|---|---|---|
| `direction` | ja | `up` oder `down` |
| `duration` | nein | Millisekunden, 100-32000. Standard: die Option *Schrittdauer* der Store (250 ms) |

```yaml
action: zeptrionair.move_step
target:
  entity_id: cover.office_blinds
data:
  direction: down
  duration: 600
```

## Store kalibrieren

`zeptrionair.calibrate` misst beide Laufzeiten, wie die Taste *Kalibrieren*: ganz hoch, runter und hoch, dann zurück zur vorherigen Position. Stoppen oder Umkehren der Store bricht ohne Änderung ab. Eine Benachrichtigung zeigt das Ergebnis. Keine Felder. Siehe [Storen](de-Storen#1-kalibrieren-empfohlen).

```yaml
action: zeptrionair.calibrate
target:
  entity_id: cover.office_shade
```

Die Aktion kehrt sofort zurück; die Kalibrierung läuft im Hintergrund. Eine Store, die fährt oder bereits kalibriert oder eine Szene speichert, antwortet mit einem Fehler.

## Name ins zApp schreiben

`zeptrionair.write_name` schreibt einen Namen und eine Gruppe (Raum) ins zApp, damit die Feller-zeptrion-App dieselben Namen zeigt wie Home Assistant.

| Feld | Erforderlich | Beschreibung |
|---|---|---|
| `name` | nein | zu schreibender Name. Standard: der Name des Kanal-Geräts in Home Assistant |
| `group` | nein | zu schreibende Gruppe (Raum). Standard: der Bereich des Geräts |

Beide sind je höchstens 32 Bytes lang; längere Texte werden gekürzt. Buchstaben mit Akzent oder Umlaut belegen 2 Bytes.

```yaml
action: zeptrionair.write_name
target:
  entity_id: cover.office_shade
```

## Smart-Taste programmieren

`zeptrionair.program_smartbutton` programmiert eine Smart-Taste eines zApp. **Das bisherige Programm der Taste wird ersetzt und kann nicht ausgelesen werden.** Das Vorgehen finden Sie unter [Smart-Tasten](de-Smartbuttons).

| Feld | Erforderlich | Beschreibung |
|---|---|---|
| `device_id` | ja | das zApp (Hub-Gerät), dessen Smart-Taste programmiert wird |
| `commands` | nein* | Liste von `{entity_id, command}` für Lichter und Storen beliebiger zApps. Befehle: `on`, `off`, `toggle`, `stop`, `open`, `close`, `recall_s1`-`recall_s4`, `dim_up`, `dim_down`, `move_open`, `move_close` sowie zeitgesteuerte wie `move_close_5000` |
| `requests` | nein* | rohe Anfragen im Feller-Format (`req`, `loc`, `pth`, `bdy`, `typ`, `hdr`, `prt`) |
| `wait` | nein | Sekunden, um die Smart-Taste zu drücken, 10-120 (Standard 60) |

\* Mindestens ein Befehl oder eine Anfrage. Das gesamte Programm ist höchstens 730 Bytes gross.

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
```

## Standardaktionen

Die üblichen Aktionen von Home Assistant funktionieren ebenfalls: `light.turn_on` / `turn_off` / `toggle` (mit `brightness` für Dimmer), `cover.open_cover` / `close_cover` / `stop_cover` / `set_cover_position` sowie die Wende-Aktionen für Storen mit einer [Wendezeit](de-Lamellen).
