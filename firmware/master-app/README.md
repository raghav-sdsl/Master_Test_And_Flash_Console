# firmware/master-app/ — APP-ONLY images (OTA, flashed at 0x10000)

Drop the **app-only** master binaries here. These are the plain build output
`build/<project-name>.bin` — do NOT merge them.

Expected names (must match firmware.json `app`):
- MasterController_Entertainment_V1.0.bin   (from project(MasterController_Entertainment_V${PROJECT_VER}))
- MasterController_Professional_V1.0.bin    (from project(MasterController_Professional_V${PROJECT_VER}))

The console's OTA path uses only these; the merged image at 0x0 is rejected
for OTA (its partition table at 0x8000 is detected and refused).
