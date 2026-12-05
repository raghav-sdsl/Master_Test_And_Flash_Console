# firmware/master/ — MERGED images (USB flash, flashed at 0x0)

Drop the **merged** master binaries here. Build them with:

    idf.py build
    idf.py merge-bin -o build/MasterController_Entertainment_V1.0_merged.bin

Expected names (must match firmware.json `files[].path`):
- MasterController_Entertainment_V1.0_merged.bin
- MasterController_Professional_V1.0_merged.bin

These contain bootloader + partition table + app (app at 0x10000), so they are
for first-time USB flashing only — NOT for OTA.
