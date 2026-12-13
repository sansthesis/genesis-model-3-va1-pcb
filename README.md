# Genesis Model 3 VA1 motherboard

A KiCad reproduction of the Sega Genesis Model 3 (MK-1461) VA1 motherboard,
board number 171-7545C, built around the Sega 315-5960 single-chip Genesis.

The board was traced from photographs of a real 171-7545C and measured
against one with calipers. It is a two-layer board, about 120 x 120 mm.

## Status

Work in progress. It has not been fabricated or tested. Check it against
a real board before ordering one.

## Opening it

Open `genesis-model-3-va1.kicad_pro` in KiCad 10. Nothing else needs installing:

- The parts KiCad's own libraries do not have are in `library/`, in the
  `Genesis3_VA1` library, with their 3D models. The project's `sym-lib-table`
  and `fp-lib-table` load them with `${KIPRJMOD}`.
- Everything else uses KiCad's stock libraries and 3D models.

## Photographs

This repo has no photographs. The layout was traced from the VA1 top and
bottom photos on ConsoleMods'
[Genesis Model 3 Information](https://consolemods.org/wiki/Genesis:Model_3_Information)
page, corrected to true scale. These were used to check it:

- [RetroRGB](https://www.retrorgb.com/): VA1 top and bottom, and VA1 beside
  VA2
- [Consoles Unleashed](https://www.consolesunleashed.com/): VA1 top with the
  compatibility-restore pins marked, and capacitor maps
- [Avid Pixel Lab](https://avidpixellab.com/): an unmodified VA1
- ConsoleMods,
  [Genesis 3 Compatibility Restore](https://consolemods.org/wiki/Genesis:Genesis_3_Compatibility_Restore)
  and [Triple Bypass Mod Model 3 VA1](https://consolemods.org/wiki/Genesis:Triple_Bypass_Mod_Model_3_VA1)

## Sources

- Pin names for the 315-5960 (Yamaha FJ3002): emu-russia,
  [SEGAChips FJ3002 pinout](https://github.com/emu-russia/SEGAChips/blob/main/FJ3002/pinout.md)
- Datasheets: Sony CXA1645, Sharp LH5P1632, OKI MSM54C864, TI LM324,
  Taiyo Yuden CM04RC, Epson SG-531. Each part's datasheet field in the
  schematic has a link where one is known.

## License

Copyright 2026 the genesis-model-3-va1 contributors.

Licensed under the Solderpad Hardware License v2.1, a wraparound of the
Apache License 2.0 (SPDX: `Apache-2.0 WITH SHL-2.1`). See `LICENSE`.

Except these footprints, which are adapted from the
[KiCad footprint library](https://gitlab.com/kicad/libraries/kicad-footprints),
compiled by the KiCad community. Like that library, they are licensed under
[CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (text in
`LICENSES/CC-BY-SA-4.0.txt`; see the
[KiCad library license](https://www.kicad.org/libraries/license/)):

- `library/Genesis3_VA1.pretty/OKI_MSM54C864-80JS.kicad_mod`: from KiCad's `Package_SO:SOJ-44_10.16x28.575mm_P1.27mm`, land size, pitch and row spacing reused at 40 pins
- `library/Genesis3_VA1.pretty/Sega_Genesis3-VA1-IC1.kicad_mod`: from KiCad's `Package_QFP:PQFP-160_28x28mm_P0.65mm`, lands lengthened inward
- `library/Genesis3_VA1.pretty/Sega_Genesis3-VA1-SW2.kicad_mod`: from KiCad's `Button_Switch_SMD:SW_SPST_EVQQ2`, named as the closest stock part; lands measured on the board

Sega, Genesis and Mega Drive are trademarks of Sega. This project is not
affiliated with or endorsed by Sega.
