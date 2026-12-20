# Cerbo-Treiber · 1.15

[Release v1.15](https://github.com/djalex95/dbus-n2k-dimmer/releases/tag/v1.15) · Gemeinsamer Treiber für LED-Dimmer und Relaiskarte. Automatische Erkennung von CAN Relay 2002 und Korrektur der Prozessbeendigung beim Abmelden privater D-Bus-Verbindungen. Auf dem Testgerät bleibt der geprüfte Entwicklungsstand 1.15-dev installiert. Der Python-Code des Release unterscheidet sich davon nur in der Versionsangabe und den Zeilenenden.

## Prüfstand 1.15-dev

Stand 20.12.2026 · Entwicklungsbranch feature/relay-auto auf Basis von v1.14. Auf dem Venus-OS-Testplatz v3.85 wurde das Python-Skript mit gesicherter Vorgängerversion getestet. Das installierte Paket bleibt v1.14. Eine Paketaktualisierung kann das Testskript ersetzen.

## Abmeldung bei CAN-Trennung · 20.12.2026

- Beim Trennen des Cerbo von Dimmer 0.2.7-dev und Relais 0.1.6-dev meldete can8 ERROR-PASSIVE und volle Sendepuffer. Nach Abmeldung des ersten Knotens wechselte die PID von 3487 auf 19679. Beide Karten behielten ihren Zustand. Nach Wiederverbindung wurden beide D-Bus-Dienste neu registriert.
- Gegenprobe auf Venus OS in einem separaten Python-Prozess mit GLib. Das explizite Schließen einer privaten BusConnection beendete den Prozess mit Exitcode 1. Mit set_exit_on_disconnect(False) erreichte er das reguläre Ende mit Exitcode 0. Die Änderung gilt nur für die privaten Verbindungen pro Gerät, die gemeinsame Treiberverbindung bleibt unverändert.
- 257 Treiberprüfungen und 140 Codec-Prüfungen bestanden. Sicherung von Skript und Konfiguration in /data/setupOptions/dbus-n2k-dimmer/before-disconnect-20261220-223251. Testskript mit SHA256 1bff354d272cc8dffe7b4735af754db554d748c5d0bd24b1e572edb6905a4a89 nach Syntaxprüfung installiert und Dienst einmal gezielt neu gestartet. Paketversion und Konfiguration unverändert.
- Nachtest bei ausgeschalteten Ausgängen. Vor, während und nach der Trennung PID 20456. Beide Knoten um 22:35:00 abgemeldet. Nach Wiederverbindung je vier Kanäle mit korrektem Typ und allen Ausgängen aus. Warnungen über volle CAN-Sendepuffer auf dem isolierten Cerbo bleiben bestehen. Kein vollständiger Busausfall der beiden Karten.

## Geräteerkennung

- [x] Automatische Erkennung von CAN Relay 2002, auch bei später Produktinformation. Für andere Geräte bleibt die explizite Kanalzuordnung möglich.
- [x] 254 Treiberprüfungen und 140 Codec-Prüfungen. Live mit leerem EXTRA viermal Type 1 und ValidTypes 2. Gemeinsame Startoption 0 auf -1 und zurück. Temporären Kanalnamen gesetzt und wieder entfernt.
- [x] [Relaiskarte 2002 Rev. 0.21](https://github.com/djalex95/CAN_RELAY_CARD_FW/tree/feature/relay-bench) über Hersteller 2042, Produkt 2002 und Modell CAN Relay erkannt. Alle Kanäle bleiben Ein/Aus. Die Relais-App 0.1.6-dev steuert die Spulen-PWM intern. Ein Dimmer wird weiter nach dem bisherigen Verfahren erkannt.
- [x] Kanalnamen werden auf dem GX gespeichert. Die gemeinsame Startoption liegt im EEPROM der Karte. Letzter bestätigter Zustand off. Die Sicherung des vorigen Treibers und seiner Konfiguration liegt am Testplatz unter /data/setupOptions/dbus-n2k-dimmer/before-auto-20261220-013622.
- [ ] Grafische Darstellung im GX-Panel prüfen. Kein Release.
