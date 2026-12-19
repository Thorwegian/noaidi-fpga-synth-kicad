# The 3D models

Copyright © 2026 Thor H. Linløkken <thj@thj.no>
License: CERN-OHL-S v2

The 3D renders of the board show each part as a 3D model of it. The
models are files in `docs/thirdparty/`. This page says whose each one
is, where it was fetched from, and where it differs from the part.

## The modules

Each of the three modules stands in a socket of two rows of female pin
headers. Its underside is 11.04 mm above the base board: the 8.5 mm of
the socket, from KiCad's model of it, and the 2.54 mm body of the
module's pin headers.

- **Tang Nano 20K**: Sipeed's model, `Tang_Nano_20K_3921.step`. It has
  the module's pin headers.
- **ESP32 module**: the model of the ESP32-S3-DevKitC-1-N8R2,
  `ESP32-S3-DEVKITC-1-N8R2.STEP`, from DigiKey's page for the part. It
  has the module's pin headers.
- **DAC module**: Adafruit's model, `6250 PCM510x I2S DAC.step`, from
  Adafruit's repository of CAD files on GitHub
  ([adafruit/Adafruit_CAD_Parts](https://github.com/adafruit/Adafruit_CAD_Parts)).
  It has no pin headers, and KiCad's model of a pin header stands in
  under each of its rows.

## The sockets

- **DIN sockets**: a model made of Lumberg's two,
  `lumberg_0105_05_with_pins_of_08-1.step`. The body is that of
  Lumberg's model of the 0105 05, with its contacts cut off at the
  body's underside. The solder pins below it are those of poles 1 to 5
  and the two ground pins of Lumberg's model of the 8-pole version, the
  0105 08-1. Those pins are where Lumberg's drawing and the footprint
  have them, which the 0105 05 model's own are not. The colours are the
  project's: dark grey for the plastic, as the part is, and tinned metal
  for the contacts and pins. The 0105 05's model is from DigiKey's page
  for the part and the 0105 08-1's from
  [Lumberg's page for the 0105](https://www.lumberg.com/en/products/product/0105),
  which carries the same file of the 0105 05 as DigiKey.
- **RCA socket**: Kycon's own model of the part, `KLPX-0848A-2-x.IGS`,
  unaltered. The housing is dark, as that of the black KLPX-0848A-2-B
  is, and the barrel reaches beyond the board's bottom edge. Kycon's
  [dimension drawing](https://cloud.kycon.com/Pub_Eng_Draw/KLPX-0848A-2-x.pdf)
  goes with it.
- **USB sockets**: a model of the Hroparts TYPE-C-31-M-12 that is not
  its maker's, `Hroparts_TYPE-C-31-M-12_model_ai03.step`. It is ai03's,
  from the KiCad library
  [ai03-2725/Type-C.pretty](https://github.com/ai03-2725/Type-C.pretty)
  on GitHub, which states no licence. It is a simplified one: a single
  solid in one colour, with twelve solder tails where the part has
  sixteen, the two of each supply and ground pair drawn as one. Its
  shell, mouth, legs and pegs are where Hroparts' drawing has them.

## The LEDs

The model in JLCPCB's library for OPSCO's SKC6812RGBW-WS, C5378724,
`SKC6812RGBW_model_EasyEDA.step`. It is the one EasyEDA's library holds
for the package `LED-SMD_4P-4.9-W4.9-LS5.0-BR`, fetched from EasyEDA by
the uuid in `docs/thirdparty/jlcpcb-library/C5378724.json`, and it
states no licence. It measures 5.1 × 4.9 × 1.6 mm over its leads, where
OPSCO's data sheet has 5.0 × 4.85 × 1.6, with the cut corner of its top
at pad 1.
