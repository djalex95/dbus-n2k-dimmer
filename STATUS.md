# Cerbo-Treiber · 1.18

[Release v1.18](https://github.com/djalex95/dbus-n2k-dimmer/releases/tag/v1.18) · Gemeinsamer Treiber für LED-Dimmer und Relaiskarte. Am 30.12.2026 nach den Dimmerprüfungen D1 bis D9 von Alex freigegeben. Das veröffentlichte Paket wurde am 30.12.2026 mit VenusPkg auf dem Cerbo-Testgerät (Venus OS v3.85, mit SetupHelper) über v1.14 installiert. Konfiguration und Einstellungen blieben gleich, Schalten von K1 am Dimmer 0.3.14 geprüft. Ohne SetupHelper nicht geprüft.

## Entsperren nach Überstrom · 29.12.2026

Bei einem ausgelösten Kanal quittiert nur noch der Schalter (Op 1), der Helligkeitsregler wird abgelehnt. 486 Treiber- und 140 Codec-Prüfungen bestanden. Am 29.12.2026 auf dem Test-Cerbo installiert (nur `dbus_n2k_dimmer.py`, SHA256 `031ef4af3f9b675a699bf5d81d9c21a4867821f89f8ca6966b8d39e68691da25`, Sicherung unter `/data/setupOptions/dbus-n2k-dimmer/before-unlock-20261229-120239/`). Einstellungen unverändert. Verhalten der Oberfläche von Alex an K1 bis K4 bestätigt: Regler springt zurück, Schalter löscht beim ersten Tipp und schaltet beim zweiten ein (Schalter nur an K1).

Danach ergänzt und am 29.12.2026 auf dem Test-Cerbo installiert (SHA256 `929f1ef27c974308760c3dc518e6adcadc3cef6f259afa830eac0d4f19925697`, Sicherung unter `/data/setupOptions/dbus-n2k-dimmer/before-trigger-20261229-203749/`): Die Fehlerliste nennt den Auslöser, „Überstrom (Software)“ oder „Überstrom (Hardware)“. Dimmer vor 0.3.14 melden weiter nur „Überstrom“. 490 Treiber- und 140 Codec-Prüfungen bestanden. Ältere Treiber zeigen die neuen Fehlerbits nur als Zahl, deshalb Firmware und Treiber gemeinsam aktualisieren.

## Dimmer Rev. 0.6.1 · 28.12.2026

[Prüfbericht](../LED_DIMMER_FW/docs/PRUEFBERICHT_REV061.md) und [Firmwarestand](../LED_DIMMER_FW/STATUS.md). Beim Vergleich mit 0.3.8-dev stimmten 22 von 22 PGN-65280-Meldungen mit D-Bus überein. Ab 0.3.10-dev können kurze Pulse auch gültige 0 oder 1 mA liefern. Der Treiber verwirft 0xFFFF weiterhin als unbekannt. Die lokalen Tests mit diesen Fällen ergaben 425 Treiber- und 140 Codec-Prüfungen ohne Fehler. Dieser Stand umfasst kein neues Cerbo-Paket.

## Schutz und Komfort · 28.12.2026

Unterstützung für Firmware 0.3.13 (Op 13/14, neue Fehlertexte E8/E9). 469 Treiber- und 140 Codec-Prüfungen bestanden. [Pfade](README.md)

**Auf dem Cerbo installiert** (Venus OS v3.85, nur `dbus_n2k_dimmer.py` ersetzt). SHA256 `bef283e12e87793162586647d5813f7995887f1e7f719f09d7383e51f30fbe23`. Sicherung unter `/data/setupOptions/dbus-n2k-dimmer/before-features-20261228-130256/`.

Am Dimmer 0.3.13 ohne Last geprüft: Anzeige aller Werte, Schreiben von vier Einstellungen mit Gegenlesen über CAN, Ablehnung von drei ungültigen Werten, Schalten K1. Bei angehobener Unterspannungsgrenze schaltete K1 ab, `ActiveErrors` und `LastError` zeigten Unterspannung K1/K2, nach dem Zurückstellen war der Fehler wieder weg. Übertemperatur am Gerät nicht ausgelöst. Die GUI wurde dabei nicht angesehen.

## GUI v2 · 27.12.2026

[Treiber 1.18-dev installiert](../output/NMEA2000_Rev061_1798369649222/cerbo-install-1.18-gui.txt), Konfiguration unverändert. SHA256 `aded09ecc01afd3b9588e764bbc9a2400966fa8d96769ed175c24e418d6207bf`. Sicherung unter `/data/setupOptions/dbus-n2k-dimmer/before-gui-diagnostics-20261227-201912/`. 399 Treiber- und 140 Codec-Prüfungen bestanden. [Simulierte Störung auf getrenntem D-Bus](../output/NMEA2000_Rev061_1798369649222/cerbo-private-dbus-1.18-dev.txt) und [sechs echte Anzeigewerte](../output/NMEA2000_Rev061_1798369649222/cerbo-118-live.txt) geprüft. [Bedienung unter Eingänge](README.md#dimmer-diagnose).

Sichtprüfung am Cerbo durch den Bediener und in der Remote Console erfolgreich. [Vergleich K1 mit 0.3.8-dev](../output/NMEA2000_Rev061_1798369649222/cerbo-118-K1-sequence.txt) mit 22 übereinstimmenden CAN- und D-Bus-Werten. Beide 10-%-Stufen ohne gültigen Messwert, nach AUS 0,00 A.

## Gerätediagnose mit 1.17-dev · 27.12.2026

Die [Installation auf dem Cerbo](../output/NMEA2000_Rev061_1798369649222/cerbo-install-1.17-boot-refresh.txt) verwendet weiterhin can8 und switch. SHA256 des aktiven Skripts `cbccca539e6b1d7e0f11696959ef068579fbe8db0ef7fc7a56d91636e0a95081`. Sicherung von 1.16-dev einschließlich Konfiguration in `/data/setupOptions/dbus-n2k-dimmer/before-diagnostics-20261227-195112/`. Die Produktinformation wird nach einem Update auch dann erneut angefordert, wenn der Bootloader vorübergehend als Modell gemeldet war. 389 Treiber- und 140 Codec-Prüfungen bestanden.

[Isolierter D-Bus-Test mit simuliertem Fehlerverlauf](../output/NMEA2000_Rev061_1798369649222/cerbo-private-dbus-1.17-dev.txt) und [Livewerte am Dimmer 0.3.8-dev](../output/NMEA2000_Rev061_1798369649222/cerbo-117-stable.txt) bestätigt. Die Diagnose ist als D-Bus-Daten verfügbar. Die Venus-OS-Oberfläche wurde nicht verändert.

## Ungültiger Kanalstrom · 27.12.2026

Am Cerbo GX mit 1.15-dev blieb nach dem Wechsel von 100 % auf 10 % an K1 der Wert 1,835 A auf `/SwitchableOutput/0/Current` stehen. Das Netzteil zeigte ca. 35 mA gesamt. [CAN-Mitschnitt und D-Bus-Werte](../output/NMEA2000_Rev061_1798369649222/cerbo-K1-100-10pct-1798371140484.txt) enthalten fünf ungültige Stromwerte (PGN 65280, 0xFFFF). Die alte Version behielt den letzten gültigen Wert bei.

**Lokal korrigiert in 1.16-dev.** Strom und Spannung werden einzeln ungültig. Nach fünf Sekunden ohne Messmeldung verfallen beide Werte des betreffenden Kanals. Die Gesamtleistung berücksichtigt die unterschiedlichen Eingangsspannungen. Bei unvollständigen Stromwerten bleiben Summe und Leistung unbekannt, der Energiezähler pausiert. [Verhalten der D-Bus-Pfade](README.md#strom-und-spannung).

**Lokale Prüfung.** 362 Treiberprüfungen und 140 Codec-Prüfungen bestanden. [Wiedergabe der Messmeldungen](../output/NMEA2000_Rev061_1798369649222/replay-1.16-dev.txt) mit simuliertem D-Bus, jeweils 391 aufgezeichnete PGN 65280 für `switch`, `dcload` und `both`, ohne Zeitabstände. K1 AUS 0 A, 10 % unbekannt, 50 % 0,317–0,320 A, 100 % 1,829–1,834 A, erneut 10 % unbekannt. Die zeitgesteuerten Ausfälle und die Rückkehr zu 0 A werden separat in `test_driver.py` geprüft.

**[Test auf Venus OS v3.85](../output/NMEA2000_Rev061_1798369649222/cerbo-private-dbus-1.16-dev.txt)** mit Python 3.12.15, privatem D-Bus und echtem Venus-OS-Dienst. Ein separater Client hat GetValue und GetText für K1, Summenstrom und Leistung abgefragt. K1 zeigte bei der Wiedergabe 0.00 A → --- → 0.32 A → 1.83 A → --- → 0.00 A. Die Spannung bei unbekanntem Strom blieb sichtbar. Auch der Ablauf der Messwerte wurde geprüft. Kein CAN-Verkehr aus dem Testprozess, keine Prüfung der grafischen Oberfläche.

**[Installation auf dem Cerbo](../output/NMEA2000_Rev061_1798369649222/cerbo-install-1.16-dev.txt)** am 27.12.2026 um 19:28 UTC. Geprüfte Sicherung von 1.15-dev, Konfiguration, Codec und Paketversion unter `/data/setupOptions/dbus-n2k-dimmer/before-current-20261227-192724/`. Nur `/data/dbus-n2k-dimmer/dbus_n2k_dimmer.py` ausgetauscht, SHA256 `574e90963d08d11012f7dfe06de20b3ef4a1c7a31b27ad8b58f49a81c7609df4`. Nur Dienst dbus-n2k-dimmer neu gestartet, PID 968 → 2941. Konfiguration unverändert, can8 und switch. Kein Release erstellt.

**[Liveprüfung K1 bestanden](../output/NMEA2000_Rev061_1798369649222/cerbo-116-K1-live.txt)** mit Dimmer 0.3.7-dev, 12 V und LED-Streifen. 21 von 21 CAN-Messmeldungen stimmen bei Strom und Spannung mit D-Bus überein. GetText lieferte 0.00 A → --- → 0.28 A → 1.79 A → --- → 0.00 A. Beide Wechsel auf 10 % löschten den vorigen Stromwert mit der ersten Meldung. Keine neuen CAN-Fehler. Die grafische Darstellung in der GUI wurde nicht visuell geprüft.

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
