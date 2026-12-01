# Vivitar FBARC108-GRY

White retro handheld. Purchased new from Five Below in 2026 for $12. The listing calls it a "Retro Handheld Gaming Console" and says it has 100+ built-in games. The model number on the unit is the 108-in-1 Chinese NES-on-a-chip board this folder is about.

Listing, saved 2026-12-01:

<https://www.fivebelow.com/products/retro-handheld-gaming-console-9258503?variant=9258504>

Style on that page: White. Variant image prefix: `9258504`. The photos below are the gallery images from that page, saved as 3000×3000 JPEGs.

The page text is only:

- Game on the go with this retro handheld gaming console! Nostalgic portable gaming device.
- With 100+ built-in games
- Country of Origin: Imported

## Retail photos

![Front](images/fivebelow-01.jpg)

Front. Portrait white shell, dark screen, cross pad, speaker grille, Reset, Select, Start, and colored X, Y, A, and B buttons.

![Front three-quarter](images/fivebelow-02.jpg)

Front three-quarter. USB-C is on the left edge, with a slide switch above it.

![Back](images/fivebelow-03.jpg)

Back. Four shoulder buttons, marked L1, L2, R1, and R2, a battery door, and the rating label.

The label reads:

- VIVITAR
- Item# FBARC108-GRY
- Input: DC 5V ⎓ 0.2A
- Battery Type: Li-ion Battery-3.7V/350mAh
- MID# 0430726
- Made in China

The opened unit was not measured to confirm the battery rating. That line is what the label prints.

![Cables](images/fivebelow-04.jpg)

USB-A to USB-C cable, and an AV cable with yellow and red RCA plugs plus a 3.5 mm plug.

![Box front](images/fivebelow-05.jpg)

Box front. It says 100+ built-in games, retro design, and 6-bit color display.

![Box front and side](images/fivebelow-06.jpg)

Box front and side.

![Box back and side](images/fivebelow-07.jpg)

Box back. The features printed there include a 2.8 inch 6-bit color display and 240 by 320 screen resolution. That is the box claim, not a measurement of this panel.

![Box back](images/fivebelow-08.jpg)

Box back, straight on.

## Opened board

Inside of this unit, component side, photographed 2026-12-01.

![Opened board](images/board.jpg)

Markings that are readable on the board:

- Main PCB: `HYX16853-3`
- Main PCB: `GCR36-V5-0707`
- Small plug-in card: `PU2019-013` and `20231214`
- The card's IC is silkscreened `U1`. The laser mark on that IC is not legible in the photo.
- FPC connector silkscreened `LCD`. The flex stiffener is marked `24`.
- `U9` is the small SOT package next to the USB-C connector, with diodes `D1` and `D3` beside it.

Parts that are visible, without a part number:

- One round black epoxy blob, with a ring of pads around it. That is chip-on-board. There is no QFP, BGA, or other packaged CPU on this side of the board. On this class of handheld that blob is the NES-on-a-chip.
- The `PU2019-013` card carries one small IC and is soldered to the main board on a single row of pins. Date on the card is 2023-12-14.
- A USB-C receptacle on the board edge.
- A round speaker with two wires.
- Several tactile switches.
- The LCD is a raw flex into the `LCD` connector. The driver chip is not on this PCB.

## USB

Plugged into Windows on 2026-12-01 at 8:38 AM. The only device that arrived was:

- Name: Unknown USB Device (Device Descriptor Request Failed)
- Problem code: 43
- Hardware ID: `USB\DEVICE_DESCRIPTOR_FAILURE`
- No vendor ID, no product ID
- No drive letter and no volume

The other removable drives on that PC were an older card reader with no media in it. They were not this console.

## Not identified

These were checked and are still unknown. They are not in this note as guesses.

- Part number on `U1`
- LCD controller. The box prints 2.8 inch, 240×320, 6-bit. The chip on the glass is still unread.
- Part number on `U9`
- Whether the USB-C data pins are wired or only VBUS is
- Which switch is which button
- What is on the other side of the PCB. The battery cell is not in `board.jpg`.
