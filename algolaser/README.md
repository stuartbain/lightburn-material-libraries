# AlgoLaser LightBurn Material Libraries

LightBurn Material Library files (`.clb`) for AlgoLaser diode laser machines. Each file is a ready-to-import set of tested cut and engrave settings, organised by material, that saves you from dialling in power/speed by hand.

The settings were taken from AlgoLaser's official material settings page and packaged into LightBurn's library format:

> https://algolaser.com/pages/material-settings-for-algolaser-machines

## What's in here

One `.clb` file per machine and laser-module power. Pick the file that matches **your machine and your laser's optical wattage**.

| File | Machine | Power | Materials | Settings |
|------|---------|-------|----------:|---------:|
| `AlgoLaser_Alpha_10W.clb` | Alpha | 10 W | 32 | 106 |
| `AlgoLaser_Alpha_22W.clb` | Alpha | 22 W | 34 | 126 |
| `AlgoLaser_Alpha_MK2_20W.clb` | Alpha MK2 | 20 W | 36 | 127 |
| `AlgoLaser_Alpha_MK2_40W.clb` | Alpha MK2 | 40 W | 34 | 131 |
| `AlgoLaser_Delta_22W.clb` | Delta | 22 W | 35 | 124 |
| `AlgoLaser_Delta_40W.clb` | Delta | 40 W | 34 | 131 |
| `AlgoLaser_DIY_KIT_2W.clb` | DIY Kit | 2 W | 26 | 26 |
| `AlgoLaser_DIY_KIT_5W.clb` | DIY Kit | 5 W | 31 | 82 |
| `AlgoLaser_DIY_KIT_10W.clb` | DIY Kit | 10 W | 32 | 106 |
| `AlgoLaser_DIY_KIT_20W.clb` | DIY Kit | 20 W | 32 | 117 |
| `AlgoLaser_DIY_KIT_MINI_5W.clb` | DIY Kit Mini | 5 W | 31 | 82 |
| `AlgoLaser_DIY_KIT_MINI_10W.clb` | DIY Kit Mini | 10 W | 32 | 106 |
| `AlgoLaser_DIY_KIT_MK2_5W.clb` | DIY Kit MK2 | 5 W | 31 | 82 |
| `AlgoLaser_DIY_KIT_MK2_10W.clb` | DIY Kit MK2 | 10 W | 32 | 106 |

*"Materials" is the number of distinct materials in the library; "Settings" is the total number of cut/engrave entries across those materials.*

## Materials covered

Each library covers a mix of woods, acrylics, papers/cardboards, and other sheet goods, for example:

- **Woods:** Birch / Basswood / Eucalyptus plywood, Bamboo, MDF, Pine, Red Oak, White Oak, Paulownia, Paulownia Plank
- **Acrylics:** Black, Dark Gray, Red, Orange, Yellow, Green, and Red Translucent
- **Plastics & composites:** White/Black ABS, PVC, 3K Carbon Fiber Board, Rubber
- **Paper & board:** White/Gray/Black Cardboard, Coated Duplex Board, Corrugated Board, Colored Paper
- **Other:** Leather, Denim, White/Navy Canvas, Dry Leaves, Coated Metal, Cold Rolled Sheet

The exact list varies slightly by file. Higher-power libraries generally include more materials and thicker cut options.

## Operations

Each material provides:

- **Engrave** — a scan/raster operation for surface marking.
- **Cut _Nmm_** — one or more line/cut operations named by stock thickness (e.g. `Cut 3mm`, `Cut 5mm`, `Cut 10mm`). The available thicknesses depend on the material and the machine's power.

## Importing into LightBurn

1. Open LightBurn.
2. Show the Library window: **Window → Library** (or toggle the *Library* panel).
3. Click **Import** (or **Load Library**) in the Library panel.
4. Select the `.clb` file that matches your machine and laser power.
5. The materials appear in the Library list. To apply settings, select a shape, then double-click the matching material/thickness entry (or drag it onto a layer).

## Important notes

- **Match the file to your hardware.** Settings are power-specific; using a 40 W library on a 5 W module (or vice versa) will give poor or unsafe results.
- **Treat these as starting points.** Real results depend on the specific material batch, focus, lens, air assist, and machine condition. Always run a test on scrap before committing to a final piece.
- **Cut thickness ≠ guaranteed single-pass cut.** Thicker stock may need multiple passes; check the entry's pass count and adjust as needed.
- **Never laser PVC / vinyl unsupervised or without proper ventilation.** Cutting PVC releases chlorine gas, which is corrosive and toxic. Follow AlgoLaser's safety guidance and use adequate fume extraction for all materials.

## Source

Settings sourced from AlgoLaser's official material settings reference:
https://algolaser.com/pages/material-settings-for-algolaser-machines
