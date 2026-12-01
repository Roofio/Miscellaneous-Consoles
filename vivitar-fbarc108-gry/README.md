# Vivitar FBARC108-GRY

White retro handheld. Purchased new from Five Below in 2026 for $12. The listing calls it a "Retro Handheld Gaming Console" and says it has 100+ built-in games. The model number on the unit is the 108-in-1 Chinese NES-on-a-chip board this folder is about.

Listing, saved 2026-12-01:

<https://www.fivebelow.com/products/retro-handheld-gaming-console-9258503?variant=9258504>

Style on that page: White. Variant image prefix: `9258504`. The eight files in `images/fivebelow-*.jpg` are the gallery images from that page.

The page text is only:

- Game on the go with this retro handheld gaming console! Nostalgic portable gaming device.
- With 100+ built-in games
- Country of Origin: Imported

## Retail photos

| File | What it shows |
|---|---|
| `images/fivebelow-01.jpg` | Front. Wide white shell, dark screen, cross pad, Select and Start, four colored face buttons. |
| `images/fivebelow-02.jpg` | Front three-quarter. USB-C is on the left edge. |
| `images/fivebelow-03.jpg` | Back. Vivitar label, shoulder buttons, a port, speaker slots. |
| `images/fivebelow-04.jpg` | Unit next to a USB cable and a composite AV cable. |
| `images/fivebelow-05.jpg` | Box front. |
| `images/fivebelow-06.jpg` | Box front and side. |
| `images/fivebelow-07.jpg` | Box back and side. |
| `images/fivebelow-08.jpg` | Box back. |

The label in `fivebelow-03.jpg` reads:

- VIVITAR
- Item# FBARC108-GRY
- Input: DC 5V
- Li-ion battery, 3.7V / 350mAh
- Made in China

The opened unit below was not measured to confirm the battery rating. That line is what the listing photo prints.

## Opened board

`images/board.jpg` is the inside of this unit, component side, photographed 2026-12-01.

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
- LCD controller and resolution
- Part number on `U9`
- Whether the USB-C data pins are wired or only VBUS is
- Which switch is which button
- What is on the other side of the PCB. The battery cell is not in `board.jpg`.
