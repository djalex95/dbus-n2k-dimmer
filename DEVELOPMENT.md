# Development notes for the Cerbo bridge

This directory started from an earlier Cerbo prototype and evolves together with
the library. README/INSTALL do not establish compatibility with every Venus
OS/GUIv2 release. Test on the intended Cerbo before installation.

This directory is a SetupHelper-style package (`version`, `setup`,
`services/`). It was split out of `NMEA2000-STM32/integrations/cerbo` with its
history. Install it with venuspkg or PackageManager, see INSTALL.md; `setup`
also works on devices without SetupHelper.

Changes in this baseline:

- `--relay-channel NAME_HEX:CHANNEL` declares actual relay hardware. It offers
  only the toggle UI type, rejects dimming/type-change requests and sends state
  commands without a PWM field. The NAME-based setting survives address changes.
  For mixed installations, repeat the flag per hardware relay channel.
- Fast Packet reassembly separates destination and sequence as well as PGN and
  source. Malformed lengths, short frames, excessive sessions, remote/error CAN
  frames and oversized DLC are rejected.
- CTest exercises the bridge codec and driver, and exchanges messages between
  the compiled C library and the actual Python codec.

Example service config (replace NAME and channel/interface):

```sh
EXTRA="--write-name --relay-channel C03C8C00FF400001:0"
```

The existing driver already keys discovered devices by NAME rather than CAN
address. It still needs live regression testing for service registration,
settings migration, offline behavior and mixed relay/dimmer installations.
ACK/error display and configuration UI beyond custom names remain development
work. Its own address persistence and complete protocol handling also need review;
the new STM32 EEPROM implementation does not automatically change the Linux node.

`config.default` keeps `CHANNEL=can8`. The live configuration is
`/data/setupOptions/dbus-n2k-dimmer/config` on the device; set the actual
SocketCAN interface there.
