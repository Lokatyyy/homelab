## 15. Oktober 2026
- Erster Tag, GitHub-Account und TryHackMe-Account erstellt
- TryHackMe "Introduction to Cyber Security" und "Inside a Computer System" gemacht
- **Gelernt:** Grundlagen von Cyber Security (Introduction to Cyber Security) und wie ein Computer aufgebaut ist (Inside a Computer System). Dazu auch, was für Jobs es in Cybersecurity gibt

## 16. Oktober 2026
- Mit GitHub vertraut gemacht
- Dieses Repo erstellt
- OverTheWire Bandit Level 0-5 abgeschlossen
- **Gelernt:** Verbindung per SSH, `ls`, `ls -la` (versteckte Dateien), `cd`, `cat`, `pwd`
- **Schwierig:** Dateinamen mit `-` und mit Leerzeichen. Gelöst mit `./` davor bzw. Anführungszeichen

## 17. Oktober 2026
- OverTheWire Bandit Level 6-11 abgeschlossen
- **Gelernt:** `base64`, `tr 'A-Za-z' 'N-ZA-Mn-za-m'`, `strings`, `uniq`, `grep`, `find`, `|`
- **Schwierig:** Die Bedingungen von `find` zu wissen und `tr 'A-Za-z' 'N-ZA-Mn-za-m'` für ROT13. Verstanden habe ich: `tr` ersetzt die Zeichen der ersten Liste der Reihe nach durch die der zweiten, und 13 Stellen sind die Hälfte des Alphabets.

## 22. Oktober 2026
**Raspberry Pi eingerichtet und abgesichert**

- Raspberry Pi OS Lite (64-bit) mit dem Raspberry Pi Imager auf die SD-Karte geschrieben, Verbindung per SSH.
- **Problem:** Der Imager brach mit "Error writing to storage device" ab. Die Karte wurde im Explorer nicht angezeigt und stand in der Datenträgerverwaltung als RAW (ohne Dateisystem).
  - **Lösung:** Als exFAT formatiert, Laufwerksbuchstaben hinzugefügt und in PowerShell mit `diskpart` und `clean` zurückgesetzt.
- **Firewall:** `ufw` installiert, SSH (Port 22) erlaubt, danach aktiviert. Regel: alles Eingehende ist blockiert, außer es wird erlaubt (Default deny).
- **SSH-Schlüssel:** Schlüsselpaar mit `ssh-keygen -t ed25519` erzeugt, öffentlichen Schlüssel in `authorized_keys` auf dem Pi abgelegt, Login mit Schlüssel getestet, danach Passwort-Login in der SSH-Konfiguration ausgeschaltet.
- Privaten Schlüssel auf einem USB-Stick gesichert, Passphrase im Passwortmanager.
- **Gelernt:**
  - `sudo` führt einen einzelnen Befehl mit Administratorrechten aus.
  - Ein Passwort wird zum Server geschickt und kann erraten werden. Ein SSH-Schlüssel braucht eine Datei plus Passphrase, und die Passphrase bleibt lokal.
  - In `ls -la` zeigen die Rechte (`drwx------`) Besitzer, Gruppe und andere. `.ssh` ist absichtlich nur für mich lesbar.
  - Konfigurationsdateien können Geheimnisse enthalten: In `~/.config/` lag ein Zugangstoken von Raspberry Pi Connect. Solche Dateien nie hochladen oder zeigen.
- **Offen:** Ist Raspberry Pi Connect aktiv, und brauche ich es? Wie funktioniert `ssh-agent`?

## 23. Oktober 2026
**Siehe pihole ordner und WireGuard**

## 24. Oktober 2026
**Siehe WireGuard README**

## 25. Oktober 2026
- Pi-hole um eine zusätzliche Blockliste erweitert und mit `pihole -g` neu geladen. Details: [pihole/README.md](pihole/README.md)
- WireGuard-Doku geschrieben: [WireGuard/README.md](WireGuard/README.md)
- Repo überarbeitet: README aktualisiert, Beschreibung und Topics ergänzt.
- **Gelernt:** Blocklisten gehören in die Adlists, nicht in die Allowlist. Dateinamen und Ordner sind bei GitHub groß-/kleinschreibungsabhängig.

## 3. Dezember 2026

- In letzter Zeit aufgrund vieler Klausuren wenig Zeit für TryHackMe gehabt.
- Mache erstmal eine kurze Pause von TryHackMe, da ich nebenbei ein neues Projekt starten möchte. Mehr dazu später.
- Alten Lenovo IdeaPad (AMD Athlon Silver 3050e, 4 GB RAM) wieder in Betrieb genommen.
- Bootfähigen USB-Stick mit Rufus erstellt und Windows durch EndeavourOS mit i3 ersetzt.
- System aktualisiert und erste Programme installiert: `fastfetch`, `btop`, `git`, `python`, `neovim`, `zsh` und `alacritty`.
- **Nächster Schritt:** Linux-System konfigurieren, individualisieren und für das neue Projekt vorbereiten.

## 4. Dezember 2026

- ZRAM eingerichtet, um die 4 GB RAM effizienter zu nutzen.
- Eigenes schwarz-burgunderrotes ASCII-Wallpaper erstellt und mit `feh` eingebunden.
- i3-Konfigurationsdatei bearbeitet und eigene Tastenkombinationen eingerichtet.
- Rofi als Programmstarter und grafische Fensterauswahl eingerichtet.
- Erste Konfigurationsfehler selbstständig mithilfe von `grep` und `i3 -C` untersucht und behoben.
- Dabei mehr über die Funktionsweise von Linux, Window-Managern und Konfigurationsdateien gelernt.
- Erste Experimente mit animierten Wallpapern.

**Offenes Problem:** Anmeldung am i3-Sperrbildschirm funktioniert momentan nicht.

**Nächster Schritt:** Sperrbildschirm-Problem beheben, Statusleiste und Terminal individualisieren und das System weiter konfigurieren.

## 20. Dezember 2026
**[STARBOY](STARBOY/README.md) – mein digitales Haustier für den Rucksack**

- Die vorinstallierte Firmware des ESP32-S3 gesichert, das runde AMOLED getestet und meine gezeichneten Augen auf das Display gebracht.
- Die Bewegungsachsen angepasst. Beim Kippen nach rechts haben die Augen anfangs nach unten geschaut. Als Nulllage habe ich die aufrechte Position gewählt, weil STARBOY später am Rucksack hängt.
- Tippen, Streicheln, Hochheben und Schütteln ausprobiert. Beim längeren Streicheln kommen jetzt kleine Herzen dazu.
- **Problem** – Schon ein Tipp neben die Augen hat die Streichelanimation ausgelöst. Im seriellen Monitor habe ich zwei erkannte Streichgesten, aber vier gestartete Animationen gesehen.
- **Gelernt** – Es hilft, den Sensoreingang und die ausgelöste Reaktion getrennt zu zählen. So konnte ich den Fehler in der Zuordnung der Gesten finden.
- **Nächster Schritt** – Das runde Einstellungsmenü im Browser testen und danach auf den ESP32 übertragen.
