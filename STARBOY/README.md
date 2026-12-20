# STARBOY ⭐

Ich baue ein digitales Haustier, das später als kleiner Stern an meinem Rucksack hängen soll. Es hat nur zwei Augen. Wenn ich es kippe, schauen sie in die Richtung, in die ich es bewege. Wenn ich es zu oft antippe, schaut es genervt zur Seite.

Die Augen habe ich selbst gezeichnet. Die Animationen wurden nach meinen Vorgaben mit KI-Unterstützung in C++ umgesetzt. Beim Ausprobieren am echten Display habe ich unter anderem die Blickrichtung, die Empfindlichkeit und das Timing angepasst.

## Hardware

- Waveshare ESP32-S3-Touch-AMOLED-1.75 mit rundem Display und 466 × 466 Pixeln
- 16 MB Flash und 8 MB PSRAM
- CST9217 für Berührungen und QMI8658 für Bewegungen
- Arduino IDE mit dem ESP32-Boardpaket 3.3.10

## Vom ersten Bild zur Bewegung

### V1.0 – Die ersten Augen

Vor dem ersten Upload habe ich den kompletten Flash inklusive Partitionen gesichert und mit einer zweiten Auslesung verglichen. Danach habe ich das Display mit dem Waveshare-Beispiel getestet. Aus den ersten blauen Augen wurden verschiedene Gesichtsausdrücke, spontane Blicke, Blinzeln und Doppelblinzeln.

Die Augen werden für jedes Bild neu berechnet. Dadurch kann STARBOY zum Beispiel mitten in einer Bewegung blinzeln.

### V1.1 – Kippen und Anhalten

Am Anfang schaute STARBOY beim Kippen nach rechts nach unten. Um den Fehler zu finden, habe ich immer nur eine Seite abgesenkt und beobachtet, wohin die Augen wandern. So konnte ich die Sensorachsen der richtigen Bildschirmrichtung zuordnen. Die normale Haltung ist jetzt aufrecht, so wie der Anhänger später am Rucksack hängt.

Die Pupillen bewegen sich etwas früher als der Rest des Auges. Am Rand wird das äußere Auge schmaler. Beim Anhalten schwingt der Blick kurz nach, weil die Bewegung wie eine gedämpfte Feder berechnet wird.

### V1.2 – Berührungen und Reaktionen

| Was ich mache | Was STARBOY macht |
|---|---|
| Ein Auge antippen | Nur dieses Auge zukneifen |
| Zweimal schnell tippen | Erschrecken und sich umschauen |
| Fünfmal schnell tippen | Genervt zur Seite schauen |
| Langsam ziehen | Der Bewegung folgen |
| Streicheln | Die Augen zu glücklichen Bögen schließen und wippen |
| Kräftig schütteln | Beide Augen samt Pupillen drehen und danach verwirrt schauen |
| Auf den Kopf drehen | Irritiert nach oben schauen |

Ein Fehler ließ sich besonders gut mit dem seriellen Monitor finden. Dort standen zwei erkannte Streichgesten, aber vier gestartete Streichelanimationen. Ein Tipp auf den Hintergrund hatte dieselbe Animation ausgelöst. Jetzt werden Tippen und Streichen getrennt ausgewertet.

Beim längeren Streicheln steigen nach etwa drei Sekunden kleine Herzen auf. Die Augen wippen bei einem Richtungswechsel mit. Die Herzen sind einzeln berechnet und verschwinden nach dem Loslassen wieder.

## Was ich bisher getestet habe

Auf dem ESP32 läuft die V1.2-Firmware. Im Ruhezustand habe ich rund 30 Bilder pro Sekunde gemessen. Am PC habe ich zusätzlich mit simulierten Bewegungen geprüft, wann die Reaktionen starten und ob die Augen im runden Display bleiben.

## V1.3 – Menü als Vorschau

Das runde Einstellungsmenü probiere ich zuerst im Browser aus. Nach drei Sekunden Gedrückthalten kann ich Augenfarbe, Pupillenfarbe, Augenform, Bewegung, Reaktionshäufigkeit und Helligkeit ändern. Der Akkustand ist dort noch simuliert. Die Einstellungen werden vorerst im Browser gespeichert.

Als Nächstes will ich das Menü auf den ESP32 übertragen, die Laufzeit mit Akku messen und ein sternförmiges Gehäuse mit abgerundeten Spitzen und USB-C-Zugang entwerfen.

[Zurück zum Lernjournal](../lernjournal.md)
