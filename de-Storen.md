<!-- languages --> [English](Covers) · **Deutsch** · [Français](fr-Stores) · [Italiano](it-Tapparelle)

# Storen

Lamellenstoren, Rollstoren und Markisen sind Storen-Entitäten mit **Öffnen**, **Schliessen** und **Stopp**. Sie zeigen *öffnet* und *schliesst* live an, auch wenn sie von der Wand aus bewegt werden.

## Was das zApp meldet

Ein zApp meldet eine Store nur als **Motor läuft** oder **Motor steht**, nie eine Position oder eine Richtung. Alles andere ermittelt die Integration:

- **Die Richtung** ergibt sich aus dem von Home Assistant gesendeten Befehl oder aus der gedrückten Wandtaste (die Integration kennt die Tastenbelegung der Smartfront).
- **Offen oder geschlossen** ergibt sich aus den Endlagen (siehe unten).
- **Die Position** ergibt sich aus den Laufzeiten (siehe [Positionsschätzung](#positionsschätzung)).

## Offen und geschlossen ohne jede Einrichtung

Das zApp schaltet den Motor ab, wenn die Store eine Endlage erreicht. Eine Fahrt, die niemand gestoppt hat (kein Stopp-Befehl, kein Tastendruck, kein Schritt, keine Szene), endete also in einer Endlage:

- eine Fahrt nach oben, die niemand gestoppt hat, zeigt **offen**;
- eine Fahrt nach unten, die niemand gestoppt hat, zeigt **geschlossen**;
- eine dazwischen gestoppte Fahrt zeigt **offen** (teilweise offen).

Eine Store in einer Endlage kann sich nur von ihr wegbewegen. Deshalb ist bei einer anderswo gestarteten Fahrt, zum Beispiel durch eine Smart-Taste an einem anderen zApp, die Richtung trotzdem bekannt, wenn die Store in einer Endlage stand. Andernfalls ist die Richtung unbekannt, und der Zustand wird bis zur nächsten vollen Fahrt *unbekannt*.

**Wandtasten, die nur bewegen, solange sie gehalten werden,** werden unterstützt: Das Loslassen der Taste gilt als Stoppen der Store.

## Positionsschätzung

Mit eingeschalteter Positionsschätzung zeigt die Store eine Position (0 % geschlossen, 100 % offen) und akzeptiert **Position setzen**. Die Position wird aus der Laufdauer des Motors und den beiden Laufzeiten berechnet: von ganz geschlossen bis ganz offen (*nach oben*) und zurück (*nach unten*). Jede Fahrt, die eine Endlage erreicht, setzt die Position genau auf 0 % oder 100 % zurück.

Es gibt drei Wege, die Laufzeiten zu erhalten:

### 1. Kalibrieren (empfohlen)

Drücken Sie die Taste **Kalibrieren** der Store oder rufen Sie die Aktion [`zeptrionair.calibrate`](de-Aktionen#store-kalibrieren) auf. Die Store:

1. fährt ganz hoch;
2. fährt ganz runter (misst *nach unten*);
3. fährt ganz hoch (misst *nach oben*);
4. kehrt an ihre vorherige Stelle zurück, falls ihre Position bekannt war.

Eine Benachrichtigung zeigt das Ergebnis, zum Beispiel *Office Shade kalibriert: Laufzeit hoch 36.4 s, runter 35.3 s.* Die Positionsschätzung schaltet sich ein. Die Kalibrierung dauert etwa drei volle Fahrten. **Stoppen Sie die Store währenddessen nicht:** Stoppen oder Umkehren bricht die Kalibrierung ab, ohne etwas zu ändern.

### 2. Laufzeiten lernen (standardmässig eingeschaltet)

Mit eingeschaltetem *Laufzeiten lernen* aktualisiert jede volle Fahrt von einer Endlage zur anderen, die niemand gestoppt hat, die Zeit dieser Richtung. Die Positionsschätzung schaltet sich von selbst ein, sobald beide Zeiten bekannt sind, sofern Sie die Storen-Einstellungen nicht mit ausgeschaltetem *Position schätzen* gespeichert haben. Sie müssen die Store nur je einmal ganz öffnen und ganz schliessen.

### 3. Von Hand eingeben

Messen Sie mit einer Stoppuhr eine volle Fahrt in jede Richtung, geben Sie beide Zeiten in den [Optionen](de-Optionen#storen) ein und schalten Sie *Position schätzen* ein. Um Ihre Zeiten zu behalten, schalten Sie *Laufzeiten lernen* aus: Sonst ersetzt die nächste volle Fahrt sie durch die gemessenen.

## Position setzen

Bei bekannter Position fährt **Position setzen** die Store dorthin und stoppt sie. Das Setzen von 0 % oder 100 % schliesst bzw. öffnet sie einfach, sodass die Store genau in der Endlage endet.

Ist die Position unbekannt (zum Beispiel direkt nach der Einrichtung), antwortet Home Assistant *Die aktuelle Position ist unbekannt. Fahre die Store zuerst ganz auf oder ganz zu.* Öffnen oder schliessen Sie sie einmal und versuchen Sie es erneut.

## Schritt-Tasten

*Schritt hoch* und *Schritt runter* bewegen die Store für kurze Zeit (die Option *Schrittdauer*, Standard 250 ms). Verwenden Sie sie für Feineinstellungen oder um die Lamellen von Lamellenstoren ohne [Wendezeit](de-Lamellen) zu wenden. Die Aktion [`zeptrionair.move_step`](de-Aktionen#store-um-einen-schritt-fahren) macht dasselbe mit beliebiger Dauer.

## Genauigkeit

Mit kalibrierten Zeiten ist die Schätzung auf wenige Prozent genau. Sie driftet, wenn die Store durch etwas bewegt wird, das die Integration nicht deuten kann. Jede volle Fahrt bis zu einer Endlage korrigiert sie.

## Verwandte Seiten

- [Lamellen](de-Lamellen): Wendesteuerung für Lamellenstoren.
- [Szenen](de-Szenen): wie Szenen bei Storen funktionieren und mitverfolgt werden.
- [Optionen](de-Optionen#storen): alle Storen-Einstellungen.
