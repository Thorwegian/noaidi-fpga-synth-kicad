# Rules

- The maintainer's edits arrive on `main`: pull before reading the design.

## Decisions and evidence

- The specification comes first. `docs/requirements.md` says what the board has to do, and a requirement that changes, changes there before the design does.

- A decision is recorded in the requirements or in its issue's body. It becomes a change to the design when the maintainer asks for the change.

- The design's intent is read before it is asked about: from the netlist, the parts, and the modules' own schematics in `docs/thirdparty/`.

- A finding states where it is (file, sheet, designator, pin), the evidence taken from the files that day, the arithmetic in full, and whether it has any electrical effect. A value that is within its specification is called acceptable in the first sentence.

- Dimensions are *never* taken from a photo.

## Files

- The root folder holds the KiCad project, the README, this file and the licence, nothing else. Scripts go in `scripts/`, documents in `docs/`, vendor documents in `docs/thirdparty/`, the circuit in text in `circuit/`.

- Vendor documents are fetched from the link in the symbol's Datasheet field. A part that enters the design brings its data sheet in the same pull request.

- Generated files are not committed: they go under `build/`, which is ignored. The exceptions are `docs/pins.md` and the README's pictures.

- The README's pictures live in `docs/images/`.

- KiCad files that were edited as text have not been opened in the KiCad GUI, and the pull request says so.

## The circuit and the board

- The board is edited in KiCad, and the circuit in text (`circuit/`) is held against it: the netlist that `circuit/board.py` writes is right when KiCad's File > Import > Netlist, set to "Link footprints using component tstamps (unique ids)", proposes no change to the board. KiCad is the authority on that.

- The KiCad project has no schematic, and the board is never updated from one in the KiCad GUI.

- The maintainer changes the board. Agents change the circuit and the libraries, *never* the board file: a change reaches the board through the maintainer's netlist import.

- The KiCad project file is the authority on the design rules. Scripts read them off the board and carry no copy of their own: a clearance, a width, a via size or an annular ring written into a script is a defect.

- JLCPCB's published limits are the authority behind the design rules, and a layout never undercuts one. Where the fab's minimum is the edge of its process the layout stays above it.

- A pull request that changes the board gives the counts of KiCad's DRC beside those of `main`, type for type, and explains a difference.

- Routing:
  - The placements are what the user meets: the LEDs stay in their corners and the connectors at the edges. The wires are autorouted.
  - SKiDL's ERC and KiCad's DRC pass, with no connection open.
  - A trace runs as far from pads as it can, with no more bends than needed. A slightly longer trace is better than one that runs close to pads.
  - An autorouter's result is a hint and the look of the picture is another. They are weighed.
  - A routed board is looked at zoomed in, and what the zoom spots is routed around. Then it is looked at zoomed out, for structural problems. Then it gets its pull request.
  - The measure is the worst case, not the typical one.

- A part has a descriptive name in the code (`cc1_pulldown`), which is also its `tag`, and a regular designator on the board (`R13`), which `circuit/designators.toml` gives it. `circuit/board.py` writes a new part's line there, with the next free number, and the table is committed with the change. Existing designators are not renumbered, a gap stays a gap, and the number of a removed part is retired.

- A footprint is linked to its part by the part's tags, from the sheet's down to its own. A designator can change and the footprint stays; a part whose tag, or whose block's tag, changes is a new part to KiCad, and its footprint loses its place.

- A net that crosses sheets is defined once, in `circuit/global_nets.py`, and imported. Every net a person may want to probe has a name. A circuit that appears twice is written once, as a function that takes its nets as arguments.

- Pins are addressed by name: the FPGA's by the symbol's names, which begin with the FPGA's pin number (`27_IOB8A`), the number the gateware's constraints use; the ESP32's by GPIO number. Unused pins are marked as not connected.

- `docs/pins.md` is written by `circuit/board.py` and *never* edited by hand. A change to the circuit is committed together with the change it makes to that file.

- A change to what a module's pin does is a change for the gateware or the firmware as well: its issue in Thorwegian/noaidi-fpga-synth is opened in the same turn.

- Apply principles of universal design to what a person touches: connectors of one kind carry their signals in one order, and what is printed on the board agrees with the documents.

- SKiDL's SVG and the KiCad schematic it generates are not used.

## Parts and the fab

- JLCPCB fabricates the board and places the surface-mount parts. The modules, the DIN and RCA sockets and the pin headers are through-hole and soldered by hand.

- The LEDs are surface-mount and soldered by hand.

- Chip parts are 0805 on KiCad's hand-solder footprints (the ones named `..._HandSolder`), and come from JLCPCB's basic library where it has the value.

- A part that JLCPCB places carries its LCSC number in the symbol's `LCSC` field.

- A part is in JLCPCB's library or it is hand-soldered. Missing and surface-mount, it is redesigned out; missing and through-hole, it is soldered by hand.

- Basic before extended: the fee of a unique extended part is paid only when no basic part does the job.

- A part is named with its LCSC number and its library class.

- A footprint that is not KiCad's own is held against the data sheet's top view and JLCPCB's package, pad by pad, before it enters the board.

- The pin 1 mark is checked with the pads: JLCPCB places by the silkscreen when it disagrees with the placement list.

- Rotations come from JLCPCB's package, *never* from a table.

## Code and documents

- The README is for a person who wants to know what the board is. The routines of developing it go in `scripts/` as scripts and in this file as rules, not in the README.

- All source files shall carry the following copyright notice:

```
Copyright © 2026 Thor H. Linløkken <thj@thj.no>
License: CERN-OHL-S v2
```

# Finding your feet

## The words

- The *base board* is this board, which sits at the bottom of the enclosure. The *front panel board* is the later one it will power and talk to.
- A *module* is a bought board that sits on headers: the Tang Nano 20K, the ESP32-S3 board, the DAC.
- The *lab jig* is the lab's set of connections to the board for the automated tests.
- The *circuit in text* is `circuit/`, and a *sheet* is one of its four files (`usb`, `esp32`, `tang_nano_20k`, `test_points`).
- The *board* is `noaidi-fpga-synth.kicad_pcb`.
- A *designator* is a part's name on the board (`R13`).
- The synth repository's `docs/glossary.md` defines the project's other terms.

## The board

- `README.md`: what is on it, the files, the build tools.
- `docs/requirements.md`: what the board has to do, and the reference the design is checked against.
- `docs/pins.md`: which pin of which module carries what, the connectors, the test points, each part's name in the code.
- `docs/yd_esp32_s3.md`: the ESP32-S3 boards in hand, which stand in for Espressif's ESP32-S3-DevKitC-1.
- `docs/thirdparty/`: the vendors' drawings, schematics and data sheets.
- `noaidi-fpga-synth.kicad_pcb`: the board. The maintainer places the parts in KiCad; the wires are autorouted.
- `noaidi-fpga-synth.kicad_pro` and `noaidi-fpga-synth.kicad_dru`: the design rules. The second names the row of JLCPCB's capability page each figure comes from.
- `noaidi-fpga-synth.kicad_sym` and `noaidi-fpga-synth.pretty/`: the project's own symbols and footprints.
- The goal is issue #5: get the board fabricated at JLCPCB, so development moves onto it.

## The tools

- `README.md` lists the scripts and the build tools. Each script says in its heading what it does and needs.
- `scripts/netlist_import.py` holds the circuit in text against the board, without running KiCad. It links footprints by tstamps unless given `--by-designator`.
- The scripts that read the board file run under the system's Python (`/usr/bin/python3`), which has KiCad's `pcbnew` module. The other Python tools live in the main checkout's `.venv/`, which serves every worktree.
- Everything generated lands under `build/`.
