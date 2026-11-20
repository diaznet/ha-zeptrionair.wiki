<!-- languages --> [English](Slats) · **Deutsch** · [Français](fr-Lamelles) · [Italiano](it-Lamelle)

# Lamellen

Lamellenstoren wenden ihre Lamellen, bevor sie zu fahren beginnen: Der erste Teil jeder Fahrt nach einem Richtungswechsel wendet die Lamellen, danach fährt die Store. Mit einer *Lamellen-Wendezeit* gibt die Integration der Store **Wende**-Steuerungen: Lamellen öffnen, Lamellen schliessen, Stopp und Lamellenposition setzen (0 % geschlossen, 100 % offen).

## Einrichten

1. Ermitteln Sie die Wendezeit: Drücken Sie bei ganz hochgefahrener Store kurz *runter* und beobachten Sie die Lamellen. Die Wendezeit ist die Zeit, welche die Lamellen zum vollständigen Wenden brauchen, meist zwischen 1 und 2 Sekunden. Sie können sie auch mit der Taste *Schritt runter* und verschiedenen Werten für *Schrittdauer* ermitteln.
2. Geben Sie sie als **Lamellen-Wendezeit** in den [Optionen](de-Optionen#storen) der Store ein. 0 bedeutet «keine Lamellen» (der Standard).
3. Kalibrieren Sie die Store erneut (siehe [Storen](de-Storen#1-kalibrieren-empfohlen)), damit die Laufzeiten die Wendezeit nicht enthalten.

## Verhalten

- Das Wenden dreht nur die Lamellen. Die Position der Store bleibt gleich.
- Nach einer Fahrt nach oben sind die Lamellen offen (100 %). Nach einer Fahrt nach unten sind sie geschlossen (0 %).
- Ist der Winkel unbekannt, nimmt die Integration an, dass die Lamellen auf der vom Ziel abgewandten Seite stehen. *Lamellen öffnen* und *Lamellen schliessen* enden dann immer ganz offen bzw. ganz geschlossen, und der Winkel ist von da an bekannt.
- Position setzen berücksichtigt das Wenden: Eine Fahrt mit Richtungswechsel wendet zuerst die Lamellen und fährt dann.

## Ohne Wendezeit

Verwenden Sie die Tasten *Schritt hoch* / *Schritt runter* oder die Aktion [`zeptrionair.move_step`](de-Aktionen#store-um-einen-schritt-fahren), um die Lamellen mit einer kurzen Motorfahrt zu wenden.
