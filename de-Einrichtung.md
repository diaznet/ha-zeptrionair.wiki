<!-- languages --> [English](Setup) · **Deutsch** · [Français](fr-Configuration) · [Italiano](it-Configurazione)

# Einrichtung

## Ein zApp hinzufügen

**Automatisch:** zApps in Ihrem Netzwerk werden erkannt (mDNS `_zapp._tcp`, `_http._tcp` bei älterer Firmware, und DHCP). Sie erscheinen unter **Einstellungen → Geräte & Dienste** als *Entdeckt*. Klicken Sie auf **Hinzufügen** und bestätigen Sie.

**Manuell:** **Einstellungen → Geräte & Dienste → Integration hinzufügen → Feller zeptrionAir**, geben Sie dann den Hostnamen oder die IP-Adresse des zApp ein, zum Beispiel `zapp-12345678` oder `192.168.1.50`.

Fügen Sie jedes zApp einmal hinzu. Jedes zApp ist ein eigener Eintrag.

> **Tipp:** Geben Sie jedem zApp eine feste IP-Adresse (eine DHCP-Reservierung in Ihrem Router). Die Erkennung funktioniert nicht immer über WLAN-Netze oder VLANs hinweg, und manche zApps antworten schlecht darauf.

## Adresse ändern

Erhält ein erkanntes zApp eine neue IP-Adresse, aktualisiert die Integration sie von selbst. Um sie von Hand zu ändern: **Einstellungen → Geräte & Dienste → Feller zeptrionAir**, Menü **⋮** des Eintrags → **Neu konfigurieren**, dann die neue Adresse eingeben. Die Adresse muss zum selben zApp gehören.

## Geräte und Entitäten

Jedes zApp wird zu einem **Gerät** (dem Hub). Jeder verwendete Kanal wird zu einem eigenen Gerät, benannt nach dem Kanal, mit dem Licht oder der Store als Hauptentität. Der im zApp gespeicherte Raum (seine *Gruppe*) wird als Bereich vorgeschlagen.

**Pro zApp:**

| Entität | Standardmässig aktiviert | Seite |
|---|---|---|
| Ereignisse *Taste N* / *Smart-Taste N* (mit einer Smartfront) | ja | [Tasten, Ereignisse und LEDs](de-Tasten-Ereignisse-und-LEDs) |
| Lichter *LED N* und *LED-Änderung rückgängig* (mit einer Smartfront) | nein | [Tasten, Ereignisse und LEDs](de-Tasten-Ereignisse-und-LEDs#smartfront-leds) |
| Taste *Neu verbinden* | ja | [Fehlerbehebung](de-Fehlerbehebung#neu-verbinden) |
| *WLAN-Signal*, *Gerätetemperatur* | nein | [Fehlerbehebung](de-Fehlerbehebung#diagnosesensoren) |
| *Verbindungen*, *Kurze Unterbrüche*, *Lange Unterbrüche* | nein | [Fehlerbehebung](de-Fehlerbehebung#diagnosesensoren) |
| Beleuchtungsstärke, Luftfeuchtigkeit (nur Sensorfronten, ungetestet) | ja | |

**Pro Kanal:**

| Entität | Standardmässig aktiviert | Seite |
|---|---|---|
| Das Licht oder die Store | ja | [Lichter und Dimmer](de-Lichter-und-Dimmer), [Storen](de-Storen) |
| Tasten *Szene 1-4 abrufen*, *Szene 1-4 speichern* | nein | [Szenen](de-Szenen) |
| Tasten *Schritt hoch*, *Schritt runter*, *Kalibrieren* (Storen) | ja | [Storen](de-Storen) |

Um eine standardmässig deaktivierte Entität zu aktivieren: Öffnen Sie die Geräteseite, klicken Sie auf die Zeile mit den ausgeblendeten Entitäten (*+N Entitäten nicht angezeigt*), wählen Sie die Entität und dann **⚙ → Aktiviert**.

## Entitäts-IDs

Home Assistant bildet Entitäts-IDs aus dem Bereich und dem Kanalnamen. Ein Kanal «Kitchen Shade» im Bereich «Kitchen» wird zu `cover.kitchen_kitchen_shade`. Sie können jede Entitäts-ID in ihren Einstellungen umbenennen. Die Beispiele in diesem Wiki verwenden kurze IDs wie `cover.office_shade`.

## Namen im zApp

Die Kanalnamen und Gruppen stammen aus dem zApp (festgelegt mit der Feller-zeptrion-App). Um die in Home Assistant verwendeten Namen zurück ins zApp zu schreiben, verwenden Sie die Aktion [`zeptrionair.write_name`](de-Aktionen#name-ins-zapp-schreiben).

## Einstellungen

Storen und Dimmer haben Einstellungen pro Kanal: **Einstellungen → Geräte & Dienste → Feller zeptrionAir → Konfigurieren**, dann einen Kanal wählen. Siehe [Optionen](de-Optionen).
