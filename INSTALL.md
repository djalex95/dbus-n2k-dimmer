# Installation auf einem GX-Gerät

`dbus-n2k-dimmer` ist ein Paket im SetupHelper-Format. Es braucht SetupHelper
aber nicht: `setup` installiert auch ohne. `<gx-ip>` ist die IP des GX, die
CAN-Schnittstelle ist im Beispiel `can8`.

## 1. Mit venuspkg (empfohlen)

venuspkg ist ein kleines Windows-Programm (github.com/djalex95/venuspkg). Es
holt die Versionen von GitHub, spielt sie per SSH ein, legt vorher eine
Sicherung an und rollt auf Wunsch zurück. Der GX braucht kein Internet.

1. Einmalig: den öffentlichen SSH-Schlüssel des PCs auf dem GX hinterlegen
   (`/data/home/root/.ssh/authorized_keys`, überlebt Firmware-Updates) und in
   venuspkg unter „Settings...“ den privaten Schlüssel eintragen.
2. GX-IP eingeben oder „Find devices...“, dann „Connect / refresh“.
3. `dbus-n2k-dimmer` auswählen, „Install / update from GitHub...“, Version
   wählen.

Weitere Knöpfe: „Roll back...“, „Restart service“, „Show log“,
„Edit config...“, „Uninstall“. Dasselbe geht auf der Kommandozeile:

```powershell
python venuspkg.py status
python venuspkg.py deploy dbus-n2k-dimmer v1.14
python venuspkg.py rollback dbus-n2k-dimmer
```

Für die Entwicklung spielt „Install local folder“ bzw.
`python venuspkg.py deploy dbus-n2k-dimmer --folder <pfad>` den lokalen Stand
ein, ohne vorher zu pushen.

## 2. Mit PackageManager

Nur wenn SetupHelper installiert ist und die klassische Oberfläche (gui-v1)
läuft, gui-v2 hat kein PackageManager-Menü:
Einstellungen → PackageManager → Inactive packages → new → Paketname
`dbus-n2k-dimmer`, GitHub-User `djalex95`, Branch/Tag `latest` → Proceed,
dann Download und Install.

## 3. Von Hand

Auf dem PC das Archiv eines Tags holen
(`https://github.com/djalex95/dbus-n2k-dimmer/archive/refs/tags/v1.14.tar.gz`)
und auf den GX kopieren:

```powershell
scp dbus-n2k-dimmer-1.14.tar.gz root@<gx-ip>:/tmp/
```

Auf dem GX:

```sh
cd /tmp && tar -xzf dbus-n2k-dimmer-1.14.tar.gz
rm -rf /data/dbus-n2k-dimmer && mv dbus-n2k-dimmer-1.14 /data/dbus-n2k-dimmer
/data/dbus-n2k-dimmer/setup install
```

## Was setup macht

* legt `/data/setupOptions/dbus-n2k-dimmer/config` aus `config.default` an,
  wenn es sie noch nicht gibt (eine `config` einer Altinstallation wird
  übernommen)
* entfernt Reste der früheren `install.sh` (Symlinks, Zeilen in `rc.local`)
* **mit SetupHelper:** installiert den Dienst über SetupHelper;
  PackageManager spielt ihn nach einem Venus-OS-Update wieder ein
* **ohne SetupHelper:** kopiert `services/dbus-n2k-dimmer` nach
  `/opt/victronenergy/service` und `/service` und trägt in `/data/rc.local`
  einen markierten Block ein, der nach einem Venus-OS-Update `setup boot`
  aufruft. Log: `/data/log/dbus-n2k-dimmer-setup.log`

## Kontrolle

```sh
svstat /service/dbus-n2k-dimmer
tail -n 20 /var/log/dbus-n2k-dimmer/current | tai64nlocal
```

Erwartete Reihenfolge im Log:

```
dbus-n2k-dimmer 1.14 laeuft auf can8
Adresse 200 beansprucht (NAME 0x…)
Adresse 14 gefunden, sammle 8 s lang die Kanaele ein
Dienst com.victronenergy.switch.n2k_can8_… angelegt, DeviceInstance 50
Adresse 14: Kanal 0 angelegt (Dimmer)
…
Adresse 14: 4 Kanaele veroeffentlicht (0, 1, 2, 3)
registered ourselves on D-Bus as com.victronenergy.switch.n2k_can8_…
```

Im GUI: **Switch-Panel** der neuen Oberfläche, je Kanal ein Regler mit
Stromanzeige unter der Karte „Beleuchtung“.

## Deinstallieren

```sh
/data/dbus-n2k-dimmer/setup uninstall     # Dienst weg, Config bleibt
sh /data/dbus-n2k-dimmer/uninstall.sh     # restlos, auch localsettings
rm -rf /data/dbus-n2k-dimmer
```

`uninstall.sh` entfernt auch die Einträge unter
`/Settings/Devices/n2kdimmer_…` (DeviceInstance, Kanaltypen, Kanalnamen,
Energiezähler), die sonst jede Neuinstallation überleben.

## Befehle zum Nachschlagen

| Zweck | Befehl |
|---|---|
| Status | `svstat /service/dbus-n2k-dimmer` |
| Log mitlesen | `tail -F /var/log/dbus-n2k-dimmer/current \| tai64nlocal` |
| Neu starten | `svc -t /service/dbus-n2k-dimmer` |
| Anhalten / starten | `svc -d …` / `svc -u /service/dbus-n2k-dimmer` |
| Einstellungen | `/data/setupOptions/dbus-n2k-dimmer/config` |
| Vordergrundlauf | `svc -d …`, dann `python3 /data/dbus-n2k-dimmer/dbus_n2k_dimmer.py --channel can8 -d` |
