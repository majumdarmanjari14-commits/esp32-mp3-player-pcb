# ESP32 MP3 Player PCB

A 2-layer, 100 x 70 mm carrier board for an MP3 player, designed in KiCad 10.

![3D view](3d-angle.png)

## Hardware
- ESP32 DevKitC (38-pin) on headers
- VS1053 audio decoder module on a header
- microSD socket sharing the SPI bus
- Previous, play and next buttons

## Design
- SPI bus shared by the SD card and VS1053, with separate chip selects
- Ground fill on both layers
- Copper keep-out under the ESP32 antenna
- 0.5 mm power tracks, 0.25 mm signal tracks
- ERC and DRC: 0 errors

## Images
![Layout](layout.png)
![Schematic](schematic.png)

## Status
Design complete, not yet fabricated. Before ordering, check the VS1053
header pin order and the ESP32 row spacing against the actual modules.


ALL IMAGES UPLOADED WITH THE FILES.
