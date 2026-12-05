# Master Test & Flash Console

Browser console for the Phantom Master controller: live test/diagnostics over
USB-CDC / BLE, first-time USB flashing (esptool-js), and OTA updates.

Serve `index.html` over http(s) (GitHub Pages or any static host) — opening it
from `file://` blocks the `firmware.json` fetch, so the firmware list stays empty.

## Firmware layout
- `firmware/firmware.json` — the manifest the console reads (names, versions, chip, paths).
- `firmware/master/`      — MERGED master images, USB flash at 0x0.
- `firmware/master-app/`  — APP-ONLY master images, OTA at 0x10000.
- `firmware/node/`        — Scoring node image.

Each folder's README lists the exact filenames expected by `firmware.json`.
When you ship a new build, replace the bins and bump `version` in `firmware.json`.
