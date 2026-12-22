# hydronode-firmware

Universal firmware for ESP32 and ESP8266, configured by the HydroNode Device Builder. `docs/OTA.md` explains updates and
signing, `docs/POWER.md` rounds, sleep and battery.

```bash
pio test -e native && pio test -e native-ota   # config parser and OTA logic, needs ../hydronode-library next to this repo
pio run -e esp32c3                             # one chip family
node tools/validate-catalog.mjs --out dist     # catalog
node tools/license-check.mjs --env esp32c3 --out dist/THIRD_PARTY_LICENSES.md
```

- The ESP8266 toolchain is x86_64. On Apple Silicon build it in Docker (`python:3.11-slim` with PlatformIO).
- `catalog/` is the source for boards, pins, drivers, sleep rules and timings. Backend and web app read the same rules, so
  times in the catalog must match what the firmware does. A driver or power mode that needs a newer firmware carries
  `minFirmware`.
- Libraries only under MIT, BSD, Apache-2.0, ISC or Zlib. LGPL-2.1 only for the Arduino cores.
- Devices in the field update over the air and roll back if the first round fails. The partition table and the
  bootloader never change over the air. Old configurations must stay readable.
- `HydroNode-Library` is pinned by tag in `platformio.ini`. CI also builds against a library branch with the same name.
- An image may fill at most 85 % of its slot, CI checks it.
- A release is `version` in `platformio.ini`, an entry in `CHANGELOG.md` and a signed tag `vX.Y.Z`. The images are signed
  afterwards with a hardware key, no one else can do that step.
- Commits are short, GPG-signed and without an AI trailer. Pull requests, merges and tags only when the maintainer asks.
