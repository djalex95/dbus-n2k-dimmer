# Cerbo-Treiber · 1.15-dev

Stand 20.12.2026 · Entwicklungsbranch feature/relay-auto auf Basis von v1.14. Auf dem Venus-OS-Testplatz v3.85 wurde das Python-Skript mit gesicherter Vorgängerversion getestet. Das installierte Paket bleibt v1.14. Eine Paketaktualisierung kann das Testskript ersetzen.

- [x] Automatische Erkennung von CAN Relay 2002, auch bei später Produktinformation. Für andere Geräte bleibt die explizite Kanalzuordnung möglich.
- [x] 254 Treiberprüfungen und 140 Codec-Prüfungen. Live mit leerem EXTRA viermal Type 1 und ValidTypes 2. Gemeinsame Startoption 0 auf -1 und zurück. Temporären Kanalnamen gesetzt und wieder entfernt.
- [x] [Relaiskarte 2002 Rev. 0.21](https://github.com/djalex95/CAN_RELAY_CARD_FW/tree/feature/relay-bench) über Hersteller 2042, Produkt 2002 und Modell CAN Relay erkannt. Alle Kanäle bleiben Ein/Aus. Die Spulen-PWM gehört ausschließlich zur separaten Prüf-App. Ein Dimmer wird weiter nach dem bisherigen Verfahren erkannt.
- [x] Kanalnamen werden auf dem GX gespeichert. Die gemeinsame Startoption liegt im EEPROM der Karte. Letzter bestätigter Zustand off. Die Sicherung des vorigen Treibers und seiner Konfiguration liegt am Testplatz unter /data/setupOptions/dbus-n2k-dimmer/before-auto-20261220-013622.
- [ ] Grafische Darstellung und gemischten Bus mit physischem Dimmer prüfen. Kein Release.
