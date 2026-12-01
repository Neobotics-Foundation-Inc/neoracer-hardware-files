# NeoRacer Hardware Files

Open hardware for the NeoRacer, the 1/12 scale autonomous race car from the Neobotics Foundation. This repo has the car's CAD, the printed parts, and the files for the OSCORE board.

![NeoRacer CAD, front left](images/neoracer-cad-hero.jpg)

## Pictures

All pictures are renders of the CAD in this repo.

| | |
| --- | --- |
| ![Side](images/neoracer-cad-side.jpg)<br>Side | ![Top](images/neoracer-cad-top.jpg)<br>Top |
| ![Rear](images/neoracer-cad-rear.jpg)<br>Rear | ![Front](images/neoracer-cad-front.jpg)<br>Front |
| ![Front suspension](images/neoracer-cad-front-corner.jpg)<br>Front suspension and steering | ![Rear suspension](images/neoracer-cad-rear-corner.jpg)<br>Rear suspension |
| ![Deck](images/neoracer-cad-deck.jpg)<br>Deck | ![Side plate](images/neoracer-cad-sidepod.jpg)<br>Side plate |
| ![Underside](images/neoracer-cad-underside.jpg)<br>Underside | ![Printed parts](images/neoracer-cad-printed-parts.jpg)<br>Printed parts |

## The model

We rebuilt the CAD in November 2026 from a teardown of a production car.

- **Printed parts:** the 9 production parts, revision RevA (June 2026).
- **Suspension, steering and drivetrain:** modeled from the real car.
- **Electronics:** Jetson (Seeed reComputer J4012), Richbeam LakiBeam 1 LiDAR, OSCORE board, ESC, servo, power switch and cables.
- **Screws:** sizes and lengths from the production design and caliper readings.

Two parts are approximate: the rear end cover, drawn from photos, and the battery, a block the size of the pack.

## Download

The CAD files use Git LFS. Install it before you clone:

```bash
git lfs install
git clone https://github.com/Neobotics-Foundation-Inc/neoracer-hardware-files.git
```

If you already cloned, run `git lfs pull`.

## Files

Files in `full-vehicle` and `3d-printed-parts` use millimeters, with Y up and the car facing -Z.

### full-vehicle

| File | Size | What it is |
| --- | --- | --- |
| `neoracer-full-vehicle.step` | 191 MB | The whole car, in color. Opens in Fusion 360, SolidWorks, Onshape and most CAD tools. |
| `neoracer-full-vehicle.FCStd` | 62 MB | The whole car in FreeCAD, in color. The parts are solids with no feature history. |
| `neoracer-full-vehicle.stl` | 99 MB | A mesh of the whole car, for viewing. |
| `neoracer-full-vehicle-2025-11.stl` | 99 MB | Old mesh from November 2025. |
| `neoracer-full-vehicle-drawing-2026-05.dwg` | 36 MB | 2D drawing of the old model from May 2026. |

### 3d-printed-parts

| File | Size | What it is |
| --- | --- | --- |
| `neoracer-printed-parts.step` | 7.1 MB | The 9 printed parts, placed as on the car. Each side plate has its N and NEORACER inlays as separate bodies for multi-color printing. Bambu Studio, PrusaSlicer and OrcaSlicer open STEP files. |
| `neoracer-battery-cap.stl` | 0.4 MB | The battery cap. |

| Part | Number | Per car | Size (mm) |
| --- | --- | --- | --- |
| Front piece | 33-1 | 1 | 62.0 x 35.0 x 30.1 |
| Tub | 33-2 | 1 | 131.9 x 223.8 x 41.4 |
| Top tray | 33-3 | 1 | 109.0 x 195.3 x 51.0 |
| Camera mount | 33-4 | 1 | 49.0 x 24.0 x 56.4 |
| Camera mount lid | 33-5 | 1 | 49.0 x 21.0 x 7.7 |
| LiDAR plate | 33-6 | 1 | 76.2 x 56.0 x 8.8 |
| LED matrix holder | 33--7 | 1 | 60.0 x 34.7 x 29.5 |
| Side plate (sidepod) | 02-7 | 2 | 4.0 x 185.3 x 32.5 |
| Hub board bottom shell | 02-8 | 1 | 43.0 x 62.0 x 5.0 |

The parts are printed in black. On the side plate, the N is red PETG (#F72323) and NEORACER is white PLA.

### oscore-board

The OSCORE board is the car's power and control board. It uses an ESP32-S3. Revision RevA, June 2026.

| File | Size | What it is |
| --- | --- | --- |
| `neoracer-oscore-schematic.pdf` | 0.7 MB | Schematic |
| `neoracer-oscore-hardware-manual.pdf` | 3.7 MB | Hardware manual: power, MCU, IMU, interfaces and limits |
| `neoracer-oscore-reference-designators.pdf` | 2.0 MB | Where each component is on the board |
| `neoracer-oscore-board.step` | 56 MB | 3D model of the board |
| `neoracer-oscore-board-front.png` | 0.7 MB | Front of the board |
| `neoracer-oscore-board-back.png` | 0.9 MB | Back of the board |
| `neoracer-oscore-board-interface.png` | 1.3 MB | What each connector is for |

### datasheets

| File | Size | What it is |
| --- | --- | --- |
| `neoracer-drive-motor-osr-m545neo-datasheet.pdf` | 0.5 MB | Drive motor, OSRBOT OSR-M545NEO: 12 V brushed DC with a 1024-line encoder. 11,000 rpm with no load, 32 W rated, 58 W peak, 207 mN·m and 21 A at stall. |

## Versions

These files come from the CAD of November 16, 2026. The May 2026 files are in commit `a7a72d9`.

## Contributing

Pull requests are welcome. If you change a part, export the STEP and STL again so the files match.

## License

CERN Open Hardware Licence Version 2, Strongly Reciprocal (CERN-OHL-S-2.0). You can use, change and make products from these designs. If you share a product or a changed design, you must share its full source under the same license. Full text: [LICENSE](LICENSE).
