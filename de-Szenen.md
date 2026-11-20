[English](Scenes) · **Deutsch** · [Français](fr-Scenes) · [Italiano](it-Scene) <!-- languages -->

# Szenen

Jeder Kanal eines zApp speichert **4 Szenen**. Diese sind im zApp selbst gespeichert und sind dieselben Szenen, die du mit den Szenentasten an der Wand oder in der Feller-zeptrion-App speicherst und abrufst.

## Abrufen und speichern

- **Tasten:** Jeder Kanal hat die Tasten *Szene 1-4 abrufen* und *Szene 1-4 speichern*. Diese sind standardmässig deaktiviert; aktiviere diejenigen, die du brauchst (siehe [Einrichtung](de-Einrichtung#geräte-und-entitäten)).
- **Aktionen:** [`zeptrionair.recall_scene`](de-Aktionen#szene-abrufen) und [`zeptrionair.store_scene`](de-Aktionen#szene-speichern), für Lichter und Storen, auch mehrere auf einmal.

**Speichern** sichert den aktuellen Zustand als diese Szene, wie das Halten einer Szenentaste an der Wand. Es ersetzt das zuvor Gespeicherte.

## Szenen bei Lichtern

Eine Lichtszene ist ein oder aus (und bei Dimmern die Helligkeit). Beim Abrufen wird das Licht geschaltet. Home Assistant merkt sich die Helligkeit von Dimmer-Szenen, die über Home Assistant gespeichert wurden.

## Szenen bei Storen

Das zApp speichert keine Position. Es speichert **«die Endlage, von der die Store kam, plus die Motorzeit von dort»**. Das erklärt, wie sich Abrufe verhalten:

- **Abgerufen von dieser Endlage aus:** eine Fahrt, direkt zur Szene.
- **Abgerufen von irgendwo sonst:** Das zApp fährt zuerst zu dieser Endlage, pausiert etwa eine halbe Sekunde und fährt dann während der gespeicherten Zeit zurück.

Ein Abruf kann die Store also zuerst nach oben fahren lassen und danach hinunter zur Szene. Das ist normal.

### Szenen von oben speichern

Feller empfiehlt, eine Szene einer Lamellenstore zu speichern, nachdem sie zuerst ganz hoch und dann auf die gewünschte Höhe hinunter gefahren ist. Die Szene endet dann mit einer Fahrt nach unten, die auch die Lamellen jedes Mal gleich schliesst.

Wenn du über Home Assistant eine Szene einer Lamellenstore speicherst, deren Position bekannt ist und die zuletzt von unten kam, erledigt die Integration das für dich: Die Store fährt ganz hoch, zurück hinunter auf dieselbe Höhe, und dann wird die Szene gespeichert. Eine Benachrichtigung zeigt den Fortschritt.

### Abrufe mitverfolgen

Mit eingeschalteter [Positionsschätzung](de-Storen#positionsschätzung):

- **Über Home Assistant gespeicherte Szenen** werden gemerkt (Attribut `scene_1` … `scene_4`, z. B. `up + 13.9 s`). Der Abruf dieser Szenen wird genau mitverfolgt, beide Fahrten, und die Store endet an der gespeicherten Position.
- **Anderswo abgerufene Szenen** (Wandtaste, App, anderes zApp) werden mitverfolgt, wenn die erste Fahrt an ihrer Dauer erkannt werden kann (sie hat eine Endlage erreicht). Die zweite Fahrt wird dann wie jede andere Fahrt verfolgt.
- **Anderswo gespeicherte Szenen** sind Home Assistant nicht bekannt. Der Abruf dieser Szenen wird Fahrt für Fahrt verfolgt; kann eine Fahrt nicht gedeutet werden, wird die Position bis zur nächsten vollen Fahrt unbekannt.

## Beispiele

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

```yaml
action: zeptrionair.recall_scene
target:
  entity_id:
    - cover.office_shade
    - light.office_ceiling
data:
  scene: 2
```

Mehr unter [Automationsbeispiele](de-Automationsbeispiele).
