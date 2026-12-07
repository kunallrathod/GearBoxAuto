# SSPGOpt

Finds the best single-stage planetary gearbox (SSPG) for a motor and a target gear ratio, and writes the parameters for its CAD model.

The optimiser tries the combinations of module, tooth counts and number of planets, and keeps the design with the lowest cost (based on mass, efficiency, face width and distance from the requested ratio).

## Getting started

1. Install Python 3.9 or newer, then the packages:

   ```powershell
   pip install numpy requests
   ```

   `requests` is only needed for the Onshape push.

2. Open a terminal in the project folder. Results are written relative to the folder you run from.

3. Run an optimisation:

   ```powershell
   python actOpt.py --motor U8_Lite --gb_type sspg --gr 6.5
   ```

   The terminal shows the chosen design (teeth, module, planets, ratio). For this command:

   | Sun | Planet | Ring | Module | Planets | Gear ratio |
   |---|---|---|---|---|---|
   | 23 | 52 | 127 | 0.6 | 3 | 6.52 : 1 |

### Options

| Option | Meaning |
|---|---|
| `--motor` | A motor name from `config_files/motors.json` (see [Motors](#motors)) |
| `--gb_type` | Gearbox type. Use `sspg` |
| `--gr` | Target gear ratio. The optimiser returns the best design within 0.05 of it |
| `--material` | `3dp` (default): PLA gears and structure. `metal`: steel gears, aluminium structure |
| `--onshape` | Also push the result into your Onshape model (see [CAD](#cad-model-onshape)) |

`--help` lists other gearbox types too, but only `sspg` can run in this project.

The ratios you can get depend on the motor's size. With `U8_Lite`, for example, whole and half ratios from 3 to 7 have a design. If the terminal says `No feasible solution found`, try a lower ratio.

## Motors

The gearbox uses **framed outrunner** motors: complete motors with their own housing and bearings, where the outer shell rotates.

| Maker | Names to pass to `--motor` |
|---|---|
| T-Motor U series | `U8_Lite`, `U8_Lite_L`, `U8_II`, `U8_II_Lite`, `U8_II_PRO`, `U10_Plus_KV80`, `U10_II` |
| T-Motor MN series | `MN5008_KV170`, `MN6007_II_KV160`, `MN7005_KV115`, `MN8012`, `MN8014`, `MN8017`, `MN1005_V2_KV90` |
| MAD | `MAD_M6C12_KV170`, `MAD_M6C10_KV150`, `MAD_M6C08_KV180`, `MAD_M6C06_KV140`, `MAD_M6C06_V3_KV160`, `MAD_1005_KV90`, `MAD_7005_KV115`, `MAD_8118_KV100`, `MAD_5008_KV170`, `MAD_5010_KV200` |
| Vector | `VT8008_SL_KV90`, `VT8015_SL`, `VT10005_SL`, `VT8020_PRO` |

Use the names exactly as written. A wrong name gives an error that lists the valid ones.

`MN5008_KV170`, `MAD_5008_KV170` and `MAD_5010_KV200` have no design at a ratio of 6.5; use a lower ratio with them.

### Peak or rated values

By default, gears are sized with each motor's peak torque and its no-load speed (48 V supply). To use rated torque and speed instead, set `"rating"` to `"rated"` in `config_files/motors.json`. Rated values for these motors are mostly estimates; each motor's `*_basis` fields in that file say where a value came from.

## Files written

Each run writes the following.

### Results

```
results/results_BruteForce_<motor>/SSPG_BRUTEFORCE_MIT_<motor>.csv
```

Holds the inputs and the chosen design: teeth, module, face widths, mass, efficiency, peak torque, cost, torque density, output bearing mass and actuator width. In metal mode the name ends in `_metal.csv`.

### CAD parameters

```
CADs/SSPG/sspg_equations.txt
CADs/SSPG/sspg_equations_onshape.txt
```

The parameters for the CAD model. The second file is the one sent to Onshape.

Every run that finds a design overwrites these two files, in either material mode. Copy them elsewhere first if you want to keep a design.

## CAD model (Onshape)

### Set up once

1. Open the [main SSPG model](https://cad.onshape.com/documents/8357c47cdbab32abb072fb47/w/40ad82d148b5ab27c0d6fc0e/e/819a90e9ecd2381eab79d327) and make your own copy of it.
2. In your copy, open the Variable Studio tab and copy the URL from the browser. In `Onshape_extension/onshape_models.json`, set `"sspg"` to that URL. It must be a workspace URL (it contains `/w/`).
3. Create your API key in Onshape:
   1. Click your name in the top right corner.
   2. Go to **My account**.
   3. Go to **Developer**.
   4. Go to **API keys**.
   5. Create a new API key and copy both keys (access key and secret key). Allow it to read and write your documents, and copy the secret key right away, as it may not be shown again.
4. Create the file `Onshape_extension/.env` and put the two keys in it. Run these from the project folder.

   **Windows** (PowerShell):

   ```powershell
   notepad Onshape_extension\.env
   ```

   Click **Yes** if Notepad asks to create the file. Paste the two lines below, then save with `Ctrl+S`.

   **Mac** (Terminal):

   ```bash
   nano Onshape_extension/.env
   ```

   Paste the two lines below, press `Ctrl+O` then `Enter` to save, and `Ctrl+X` to exit.

   **File contents** (the same on both), with your own keys:

   ```
   ONSHAPE_ACCESS_KEY=your-access-key
   ONSHAPE_SECRET_KEY=your-secret-key
   ```

   The file name is exactly `.env`, with nothing before the dot and no `.txt` after it. Files starting with a dot are hidden on Mac; press `Cmd+Shift+.` in Finder to see them.

   Do not share or commit this file.

### Push a design

Optimise and push in one step:

```powershell
python actOpt.py --motor U8_Lite --gb_type sspg --gr 6.5 --onshape
```

Or push the last result again without re-optimising:

```powershell
python Onshape_extension/set_values.py --gb_type sspg
```

Before writing, a named version is saved in Onshape so that you can roll back. Afterwards the values are read back, and any variable that did not take is listed.

## Build

Export the printed parts from the CAD model to STL. The model shows which standard bearings to fit.

A [mass analysis spreadsheet](https://docs.google.com/spreadsheets/d/1QYUox6946nNlciWFAQ1L-EqQNLNdAT6GV0OtC5uI0eU/edit?usp=sharing) is also available.
