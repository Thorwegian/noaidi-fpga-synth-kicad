# Files

Copyright © 2026 Thor H. Linløkken <thj@thj.no>
License: CERN-OHL-S v2

The root folder holds the KiCad project, the README, `AGENTS.md` and
the licence. Scripts go in `scripts/`, documents in `docs/`.

## The KiCad project

- `noaidi-fpga-synth.kicad_pro`, `.kicad_pcb`, `.kicad_dru`: the KiCad
  project, which holds the board and its design rules. It has no
  schematic: the circuit is in `circuit/`.
- `noaidi-fpga-synth.kicad_sym` and `noaidi-fpga-synth.pretty/`: the
  project's own symbols and footprints (the two modules, the DAC, the
  DIN sockets, the RCA and USB-C connectors).
  - The ESP32 module's footprint is Espressif's, from
    [espressif/kicad-libraries](https://github.com/espressif/kicad-libraries)
    (CC-BY-SA 4.0 with the exception KiCad's own libraries have), with a
    keep-out for copper fills under the antenna and, beside each pad of
    pins 23 to 44, a second hole 2.54 mm further out on the same copper:
    Espressif's board has its pin rows 22.86 mm apart, the HW-678 has
    them 25.4 mm apart, and either plugs in.
  - The USB sockets' footprint, `USB_C_Receptacle_HRO_TYPE-C-31-M-12`,
    is the one of that name in KiCad's library `Connector_USB` (the same
    licence), naming a 3D model that the repository holds: KiCad's names
    one that KiCad does not ship.

## The circuit in text

`circuit/` describes the board's circuit in Python with SKiDL, and it is
where the circuit is designed. It holds the parts chosen for
fabrication: 0805 resistors and capacitors, H11L1 optocouplers, two
surface-mount USB-C sockets (one for power, one for the ESP32's USB
data), no ferrite bead, and one S/PDIF coaxial output (J3, the 96 kHz
stream; the 48 kHz stream is on its header only).

- One file per sheet: `usb.py`, `esp32.py`, `tang_nano_20k.py`,
  `test_points.py`.
- `global_nets.py`: the nets that cross sheets.
- `parts.py`: the parts used on more than one sheet.
- `board.py`: the whole board. It writes the netlist and `docs/pins.md`.
- `kicad_netlist.py`: the netlist, as KiCad's PCB editor takes it
  without proposing a change to the board.
- `net_classes.py`: the classes of nets, which give the tracks of their
  nets their width and clearance, and their vias their size.
- `pin_map.py`: `docs/pins.md`, written from the circuit by `board.py`.
- `designators.toml` lists each part's designator by the path of tags
  that leads to the part (`esp32.midi1_input.opto` is U3), and
  `designators.py` gives every part its designator from it: the sheets
  name none. `board.py` writes a new part's line into it, with the next
  free number, and retires the designator of a part that is gone.
- `esp32_minimal.py` is the ESP32-S3-WROOM-1 module with the least that
  belongs to it, after Espressif's ESP32-S3-DevKitC-1; no sheet uses it,
  as the board carries the bought module.

## Scripts

- `scripts/render.sh`: makes the board's images in the README, into
  `build/` (the README shows the copies in `docs/images/`), with
  `kicad-cli` (KiCad 10), and with them the view at an angle from the
  other side, the sockets at the board's top edge facing the camera
  (`build/pcb-iso-rear.jpg`). `scripts/crop.py` trims each 3D render to
  the board and the parts on it, what reaches beyond the board's edge
  included, and `scripts/parts_picture.py` numbers the parts in the view
  from above (`build/pcb-parts.jpg`).
- `scripts/render_enclosure.sh`: renders the board in a clear acrylic
  enclosure, lit in the dark by LEDs inside the acrylic, into
  `build/enclosure-<shot>.png`, one picture for each of its shots, with
  `kicad-cli` and Blender. `scripts/enclosure_scene.py` builds the scene
  around the board's 3D model, with an opening in the wall for each part
  at an edge, lists the shots and says how the light is modelled. The
  README's picture under The enclosure is its shot `left-bottom-low`.
- `scripts/layout_pictures.py`: pictures of the board's copper and print
  to judge a layout by: the whole board, its quarters, tiles small
  enough for an agent to see every track, each layer with its fill, and
  the fills laid over each other.
- `scripts/fab_files.py`: writes what JLCPCB's order page takes into
  `build/fab/`: the Gerber and drill files as one archive, the list of
  the parts JLCPCB places, and the list of where each of them sits.
- `scripts/cost_estimate.py`: prints what an order of the board costs at
  JLCPCB, delivered to Norway with VAT: the parts and the assembly fees
  fetched from JLCPCB as it runs, the bare boards and shipping at the
  prices read from JLCPCB's quote page.
- `scripts/netlist_import.py`: what KiCad's File > Import > Netlist
  would list for the netlist `circuit/board.py` writes and the board, in
  the dialog's own wording and without running KiCad, so that a mistake
  in the circuit is found before anyone opens the board. It links
  footprints by their tstamps, the dialog's "Link footprints using
  component tstamps (unique ids)", unless it is given `--by-designator`.
  KiCad's dialog is the authority; this is the check that comes first.

What the scripts need installed is in
[dependencies.md](dependencies.md).

## Documents

- `AGENTS.md`: the rules for AI agents working in this repository, who
  does what, and where to start reading.
- [requirements.md](requirements.md): what the board has to do; the
  circuit and the layout are checked against it.
- [pins.md](pins.md): which pin of which module carries what, the
  connectors, the test points, and each part's name in the code.
  Written by `circuit/board.py`; not edited by hand.
- [yd_esp32_s3.md](yd_esp32_s3.md): the YD-ESP32-S3, the design of the
  ESP32-S3 boards in hand, and those boards in detail.
- [models.md](models.md): the 3D models the renders show, and where each
  comes from.
- [dependencies.md](dependencies.md): the build tools.

## The vendors' documents

`docs/thirdparty/` holds the vendors' documents the board is drawn from.

Mechanical:

- The 3D models, which [models.md](models.md) describes.
- The Tang Nano 20K's dimension drawing (`.pdf`, `.dxf`).
- The HW-678's manual from its seller (`.pdf`) and the dimension drawing
  of the YD-ESP32-S3, the design it copies, from its designer (`.pdf`).
- The Adafruit PCM510x's fab print with its dimensions.
- Kycon's dimension drawing of the KLPX-0848A-2-x RCA socket, which has
  the recommended PCB layout.

Electrical:

- The Tang Nano 20K's schematic and pinout, and the GW2AR data sheet.
- The ESP32-S3-DevKitC-1 user guide and pinouts, and Espressif's
  reference design for that board (v1.1) in a folder of its own: the
  schematic, the layout as a PADS file, the Gerber files, the
  fabrication requirements, the bill of materials and the placement
  list.
- The YD-ESP32-S3's schematic (V1.4) from its designer.
- The Adafruit PCM510x guide and schematic.
- The 6N138 MIDI input circuit and the TOTX1950A optical transmitter's
  data sheet.

The board's own parts, from the links in their symbols' Datasheet
fields:

- The LM66100 ideal diode (U6, U7).
- The H11L1 optocoupler (U3, U4): onsemi's data sheet, which the symbol
  names, and Everlight's, whose part is the one chosen.
- The 1N4148W diode (D1, D2).
- The Lumberg 0105 DIN socket (J1, J2).
- The Kycon KLPX RCA socket (J3).
- The Hroparts TYPE-C-31-M-12 USB-C socket (J9, J14): its drawing.
- OPSCO's SKC6812RGBW LED (D3 to D6).

Parts that are not on the board:

- The 6N138 optocoupler and the GCT USB4085 USB-C receptacle
  (specification and drawing).
- The parts of `circuit/esp32_minimal.py`: the ESP32-S3-WROOM-1 module
  and JSCJ's SS8050 transistor.
