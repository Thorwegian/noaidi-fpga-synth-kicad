# Noaidi FPGA Synth: the board

![The board on a workbench, switched on and waiting for you with a hug of sound: the keyboard's cable is in, and a small light answers each note you play](docs/images/board-on-the-bench.jpg)

The board on the bench, switched on and waiting for you.

The circuit board of the Noaidi synthesizer, drawn in KiCad. One is
built and plays. The gateware and firmware that run on it live in
[Thorwegian/noaidi-fpga-synth](https://github.com/Thorwegian/noaidi-fpga-synth),
and the synth itself is presented at [thj.no/synth](https://thj.no/synth/).

## What is on it

<a href="docs/images/pcb-parts.jpg"><img src="docs/images/pcb-parts.jpg" width="476" height="929" alt="The board seen from above, its parts numbered 1 to 8"></a>

The board is a carrier for three off-the-shelf modules and the few parts
around them, numbered as in the picture:

1. **Two DIN MIDI inputs** (J1, J2) through H11L1 optocouplers (U3, U4),
   the six-legged part below each socket: one for the keyboard, one for
   the dev host.
2. **ESP32-S3-DevKitC** (U1) on headers: MIDI, voices, presets and the
   console. The picture shows Espressif's board; the boards in hand are
   copies with the same pin layout (`docs/yd_esp32_s3.md`).
3. **Tang Nano 20K** (U2) on headers: the sound engine.
4. **Adafruit PCM510x I2S DAC module** (U5): analog audio out, on its
   own 3.5 mm jack and on a pin header.
5. **RCA socket** (J3): S/PDIF out.
6. **USB-C socket for power** (J9), into each module's 5 V rail through
   an LM66100 ideal diode (U6, U7).
7. **USB-C socket for data** (J14): the ESP32's USB data pair, below the
   module's USB pins.
8. **Pin headers** for the second SPI bus, two I2C buses, UART0, I2S and
   S/PDIF, the ESP32 module's 5 V beside the UART for a front panel
   board, and 29 test points.

Not numbered in the picture: **four RGBW LEDs** (D3 to D6), one in each
corner, in a chain on the ESP32's GPIO21 through a buffer (U8), for a
light inside the case.

Two layers, 78.43 × 160.58 mm by `kicad-cli pcb export stats`, both
filled with ground. The modules, the DIN and RCA sockets, the pin
headers and the test points are through-hole; the other parts are
surface-mount.

The circuit is written as text, in `circuit/`, and that is where it is
designed. The board is laid out in KiCad, and the two are held against
each other through the netlist.

## Built

![A close-up of the two DIN MIDI sockets with a MIDI cable in one of them, and two lit LEDs of the case light: one behind the plug, one at the board's corner](docs/images/case-light-at-the-midi-sockets.jpg)

The board is built and runs: the photograph at the top of the page
shows one on the bench with the three modules on their headers. It is
played from a keyboard on the DIN sockets, over USB and over Bluetooth,
and it sounds through the analog output. The LEDs of the case light
answer the notes that are played. On a lab supply it draws at most
250 mA; what was running in that reading is in
[docs/requirements.md](docs/requirements.md).

## The enclosure

![A 3D render of the board in a clear acrylic enclosure on a dark surface, lit from inside in magenta, amber and cyan](docs/images/enclosure-left-bottom-low.jpg)

The board is going into a clear acrylic enclosure, lit from inside by
the case light. The picture is a 3D render, and its enclosure is the
picture's own: it decides nothing about the one that will be built.

## Layout

![A 3D render of the board from above at an angle](docs/images/pcb-iso.jpg)

Front copper and silkscreen:

![Front copper and silkscreen](docs/images/pcb-front.svg)

Back copper, mirrored:

![Back copper, mirrored](docs/images/pcb-back.svg)

The parts in the 3D renders are 3D models of them. Whose each model is,
and where it differs from the part, is in
[docs/models.md](docs/models.md).

## Having one made

If you have the board made yourself: this is a development version, and
it has a few bugs that we correct by hand on our own boards. Ask in the
issues before you order, and we will tell you which.

`scripts/fab_files.py` writes what the fab's order page takes: the
Gerber and drill files, the list of the parts the fab places, and the
list of where each of them sits.

## Where things are

- [docs/requirements.md](docs/requirements.md): what the board has to
  do. The circuit and the layout are checked against it.
- [docs/pins.md](docs/pins.md): which pin of which module carries what,
  the connectors, the test points, and each part's name in the code.
- [docs/yd_esp32_s3.md](docs/yd_esp32_s3.md): the ESP32-S3 boards in
  hand, which stand in for Espressif's.
- [docs/files.md](docs/files.md): every file and folder, the scripts
  among them.
- [docs/dependencies.md](docs/dependencies.md): the tools to install.
- [docs/models.md](docs/models.md): the 3D models in the renders.
- `docs/thirdparty/`: the vendors' drawings, schematics and data sheets.
- [AGENTS.md](AGENTS.md): the rules for AI agents working in this
  repository.

Elsewhere:

- The gateware and firmware:
  [noaidi-fpga-synth](https://github.com/Thorwegian/noaidi-fpga-synth).
- The instrument: [thj.no/synth](https://thj.no/synth/).

## Questions

Questions and bug reports are welcome in the issues, and we answer
them.

Copyright © 2026 Thor H. Linløkken <thj@thj.no>
License: [CERN-OHL-S v2](LICENSE.txt)
