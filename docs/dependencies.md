# Build tools

Copyright © 2026 Thor H. Linløkken <thj@thj.no>
License: CERN-OHL-S v2

`kicad-cli` (KiCad 10), `pdftoppm` (poppler-utils) and `blender` (4,
with Cycles, for `scripts/render_enclosure.sh`) come from the system's
packages, and so does the Python with KiCad's `pcbnew` module and Pillow
(python3-pil) that the scripts which read the board file run under. The
other Python tools are listed in `scripts/requirements.txt` and live in
a virtual environment, `.venv/` at the root, which is not committed:

    python3 -m venv .venv
    .venv/bin/pip install -r scripts/requirements.txt
    source .venv/bin/activate

- `skidl`: circuits described in Python. It is not in Ubuntu's packages.
  It finds KiCad's symbol libraries through the environment variable
  `KICAD10_SYMBOL_DIR` (`/usr/share/kicad/symbols` on Ubuntu). It also
  looks for KiCad 5 to 9 on every run, and warns about each one that is
  not installed. `circuit/.skidlcfg` gives those five an empty answer; it
  is read from SKiDL's own folder, where it is put once on each machine
  (`~/Library/Application Support/skidl` on macOS):

      mkdir -p ~/.local/share/skidl
      cp circuit/.skidlcfg ~/.local/share/skidl/
- `pillow`: for `scripts/crop.py` and `scripts/parts_picture.py`.
