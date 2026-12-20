# Cerbo-Treiber · 1.15-dev

Lokaler Entwicklungsbranch feature/relay-auto auf Basis von v1.14. Auf dem Venus-OS-Testplatz v3.85 wurde das Python-Skript mit gesicherter Vorgängerversion getestet. Das installierte Paket bleibt v1.14. Eine Paketaktualisierung kann das Testskript ersetzen.

- [x] Automatische Erkennung von CAN Relay 2002, auch bei später Produktinformation. Für andere Geräte bleibt die explizite Kanalzuordnung möglich.
- [x] 254 Treiberprüfungen und 140 Codec-Prüfungen. Live mit leerem EXTRA viermal Type 1 und ValidTypes 2. Gemeinsame Startoption 0 auf -1 und zurück. Temporären Kanalnamen gesetzt und wieder entfernt.
- [ ] Grafische Darstellung und gemischten Bus mit physischem Dimmer prüfen. Kein Release.
