# NeoRacer Hardware Files

This repository holds the open hardware for the NeoRacer, the 1/10 scale autonomous racing car built by the Neobotics Foundation. It has the complete CAD of the car in FreeCAD, STEP and STL, the parts that you print yourself, and the open electrical documents for the OSCORE power and control board.

If you just want to print the parts, jump to [3d-printed-parts](3d-printed-parts/). If you want the whole car in your CAD tool, start with [full-vehicle](full-vehicle/). If you want the electronics, the schematic and hardware manual are in [oscore-board](oscore-board/). If you want the specs of a bought part, like the drive motor, look in [datasheets](datasheets/).

![The NeoRacer CAD from the front left](images/neoracer-cad-hero.jpg)

## The car

The CAD was rebuilt in November 2026 from a full teardown of a production car. Each part is drawn from its source: the production print files for the printed parts, the makers' models and datasheets for the bought parts, and caliper readings and photos of the real car for the rest. Every picture here is rendered from this CAD.

| | |
| --- | --- |
| ![Side view](images/neoracer-cad-side.jpg)<br>Side, from the right | ![Top view](images/neoracer-cad-top.jpg)<br>Top |
| ![Rear view](images/neoracer-cad-rear.jpg)<br>Rear right | ![Front view](images/neoracer-cad-front.jpg)<br>Front |
| ![Front suspension and steering](images/neoracer-cad-front-corner.jpg)<br>Front left corner: shock, arms on their hinge pins, knuckle on its ball studs, steering turnbuckle | ![Rear suspension](images/neoracer-cad-rear-corner.jpg)<br>Rear right corner: shock on the rear tower, rear end cover |
| ![The deck from above](images/neoracer-cad-deck.jpg)<br>The deck from behind: LED matrix, LiDAR, Jetson computer | ![Side plate](images/neoracer-cad-sidepod.jpg)<br>Side plate with its red N and white NEORACER inlays |
| ![Underside](images/neoracer-cad-underside.jpg)<br>Underside | ![Printed parts](images/neoracer-cad-printed-parts.jpg)<br>The printed parts alone, where they sit on the car |

What the model has:

- **Printed parts:** the nine production prints at revision RevA (June 29, 2026), including the hub board's bottom shell.
- **Suspension:** all four corners as on the real car. The arms swing on hinge pins and end in ball studs that hold one knuckle per corner. The wheels turn on bearings in the knuckles. The shocks and their springs sit on the front and rear towers.
- **Steering:** the linkage from the servo through the cranks and turnbuckles to both front knuckles. At full lock the inner front wheel turns 30 degrees.
- **Drivetrain:** the OSRBOT drive motor, a 14 tooth pinion on a 48 tooth spur gear (module 0.8), the front and rear differentials, and the drive shafts to the wheels.
- **Electronics:** the Jetson computer (Seeed reComputer J4012 with a Jetson Orin NX), the Richbeam LakiBeam 1 LiDAR, the OSCORE hub board and the power switch as their makers' models, and the ESC and the steering servo drawn to the real car's, all in color, with the leads between them on their plugs.
- **Fasteners:** the screws by size, length and type, from the production design and the teardown's caliper readings.

Two parts are not exact. The rear end cover over the rear gearbox is drawn from photos, so it is in the full car but not in the printed parts. The battery is a block the size of the pack, not a model of a particular pack.

## Before you clone

The CAD files are large, so they are stored with [Git LFS](https://git-lfs.com). Install it once before cloning or the big files will come down as small text pointers instead of real geometry:

```bash
git lfs install
git clone https://github.com/Neobotics-Foundation-Inc/neoracer-hardware-files.git
```

If you already cloned without LFS, run `git lfs pull` inside the repo to fetch the real files.

## What is in here

The files are split into folders. `full-vehicle` is the complete car. `3d-printed-parts` is the subset you fabricate yourself. `oscore-board` is the custom electronics, the OSCORE power and control board. `datasheets` holds the manufacturers' datasheets for the parts the car is built from. `images` holds the pictures on this page. Every file name starts with `neoracer-` so it still tells you what it is after you download it on its own.

The files in `full-vehicle` and `3d-printed-parts` share one frame: millimeters, y up, the car facing -z, x to its right.

### full-vehicle/ (the whole NeoRacer)

| File | Format | Size | What it is |
| --- | --- | --- | --- |
| `neoracer-full-vehicle.FCStd` | FreeCAD file | 62 MB | The whole car in [FreeCAD](https://www.freecad.org): 2,269 parts as solids, in color, grouped as chassis, electronics, fasteners, printed, wheel and wiring, plus the bought parts' models and the decals. Open it to measure, cut sections, or take a part out and change it. The parts are plain solids, so they have no feature history. |
| `neoracer-full-vehicle.step` | STEP (ISO 10303) | 191 MB | The same car, groups and colors in a neutral CAD format. It opens in Fusion 360, SolidWorks, Onshape, Inventor, and most other tools. |
| `neoracer-full-vehicle.stl` | STL mesh | 99 MB | Every part as triangles within 0.05 mm of its surface, 2.07 million triangles in one file. For viewing and renders. It is geometry only, with no colors and no parts. |
| `neoracer-full-vehicle-2025-11.stl` | STL mesh | 99 MB | An earlier mesh export from November 2025, kept for reference. |
| `neoracer-full-vehicle-drawing-2026-05.dwg` | DWG drawing | 36 MB | The 2D drawing set of the earlier model (May 2026). It does not show the current car. |

### 3d-printed-parts/ (what you print)

| File | Format | Size | What it is |
| --- | --- | --- | --- |
| `neoracer-printed-parts.step` | STEP (ISO 10303) | 7.1 MB | The nine printed parts where they sit on the car, in their colors. Each side plate comes with its N and NEORACER inlays as separate bodies, for printing in a second and third color. Bambu Studio, PrusaSlicer and OrcaSlicer open STEP files directly: import it, split it into its parts, and lay each part on the bed. |
| `neoracer-battery-cap.stl` | STL mesh | 0.4 MB | The battery cap, exported on its own and ready to drop straight into a slicer. A small standalone print, useful as a first test or a quick replacement. |

| Part | Number | On the car | Size (mm) |
| --- | --- | --- | --- |
| Front piece | 33-1 | 1 | 62.0 x 35.0 x 30.1 |
| Tub | 33-2 | 1 | 131.9 x 223.8 x 41.4 |
| Top tray | 33-3 | 1 | 109.0 x 195.3 x 51.0 |
| Camera mount | 33-4 | 1 | 49.0 x 24.0 x 56.4 |
| Camera mount lid | 33-5 | 1 | 49.0 x 21.0 x 7.7 |
| LiDAR plate | 33-6 | 1 | 76.2 x 56.0 x 8.8 |
| LED matrix holder | 33--7 | 1 | 60.0 x 34.7 x 29.5 |
| Side plate (sidepod in the STEP) | 02-7 | 2 | 4.0 x 185.3 x 32.5 |
| Hub board bottom shell | 02-8 | 1 | 43.0 x 62.0 x 5.0 |

The production prints are black. The side plate's N is red (PETG, #F72323 in the production print) and NEORACER is white (PLA).

### oscore-board/ (the power and control board)

The OSCORE board is the NeoRacer's custom electronics, a power-distribution and control PCB built around an ESP32-S3. These are its open electrical documents at revision RevA (June 2026).

| File | Format | Size | What it is |
| --- | --- | --- | --- |
| `neoracer-oscore-schematic.pdf` | PDF | 0.7 MB | The full schematic. Start here to see how the board is wired, from the power rails through the ESP32-S3 to every connector. |
| `neoracer-oscore-hardware-manual.pdf` | PDF | 3.7 MB | The hardware manual: power system, the MCU, the onboard IMU, every interface, and the electrical limits. The reference for using or modifying the board. |
| `neoracer-oscore-reference-designators.pdf` | PDF | 2.0 MB | The reference-designator map. Use it to find any component from the schematic on the physical board. |
| `neoracer-oscore-board.step` | STEP (ISO 10303) | 56 MB | The board's 3D model in a neutral CAD format, for fit checks and enclosure design. Opens in any CAD tool. |
| `neoracer-oscore-board-front.png` | PNG | 0.7 MB | A render of the front of the board. |
| `neoracer-oscore-board-back.png` | PNG | 0.9 MB | A render of the back of the board. |
| `neoracer-oscore-board-interface.png` | PNG | 1.3 MB | The annotated interface map: every connector and what it is for. |

### datasheets/ (the parts the car is built from)

These are the manufacturers' own documents for parts the NeoRacer uses, kept here so the specs are in one place.

| File | Format | Size | What it is |
| --- | --- | --- | --- |
| `neoracer-drive-motor-osr-m545neo-datasheet.pdf` | PDF | 0.5 MB | The drive motor, the OSRBOT OSR-M545NEO: a 12 V brushed DC motor with a 1024-line magnetic encoder. 11,000 rpm with no load, 32 W rated and 58 W peak, 207 mN·m and 21 A at stall. Also the speed, current, power and efficiency curves, the encoder pinout, and the mounting drawing. Product manual v1.0, June 2026. |

## The formats

The car ships in several formats because no single file suits every use.

| Format | Role | What you do with it |
| --- | --- | --- |
| FreeCAD | The whole car as solids | Open it to measure, cut sections, or change a part and export it again. |
| STEP | Neutral CAD interchange | Import it into almost any CAD tool without losing the solid model. Good for measuring or referencing. Many slicers read it too. |
| STL | Mesh | A mesh describes a shape as a surface of many small triangles rather than as a solid model with editable dimensions, so it carries geometry only and no editing history. |
| DWG | 2D drawing | A flat technical drawing of the earlier model, for reference. |

## Picking the right file

- You want to change the car: open `neoracer-full-vehicle.FCStd` in FreeCAD.
- You use a different CAD tool: open `neoracer-full-vehicle.step`.
- You want to print parts: open `3d-printed-parts/neoracer-printed-parts.step` in your slicer, or grab `neoracer-battery-cap.stl` for a single part.
- You want a 3D view without CAD: open `neoracer-full-vehicle.stl` in any mesh viewer.
- You want to understand the electronics: open `oscore-board/neoracer-oscore-schematic.pdf`, then the `oscore-board/neoracer-oscore-hardware-manual.pdf`.
- You are designing an enclosure or checking fit around the board: open `oscore-board/neoracer-oscore-board.step`.
- You need the drive motor's specs or its encoder wiring: open `datasheets/neoracer-drive-motor-osr-m545neo-datasheet.pdf`.

## A note on versions

The files in `full-vehicle` and `3d-printed-parts` were made in December 2026 from the CAD of November 16, 2026. The earlier files, from May 2026, are in the repository's history: check out commit `a7a72d9` to get them. `neoracer-full-vehicle-2025-11.stl` and `neoracer-full-vehicle-drawing-2026-05.dwg` are kept for reference only. When you export new files, please keep these names so the history stays readable, and add a date to a name only when you are deliberately archiving an old export.

## Contributing

Improvements are welcome: better tolerances, easier prints, lighter parts, new revisions. Change the part in the FreeCAD file, export the STEP and STL again so every format stays in sync, and open a pull request that explains what changed and why. By contributing you agree to license your work under the same terms as the rest of the repository.

## License

The hardware in this repository is released under the CERN Open Hardware Licence Version 2, Strongly Reciprocal (CERN-OHL-S-2.0). In short, you are free to use, study, modify, and distribute these designs, including making physical products from them. In return, if you distribute a product or a modified design, you have to share your complete source under the same license and keep the notices intact. The full text is in [LICENSE](LICENSE).
