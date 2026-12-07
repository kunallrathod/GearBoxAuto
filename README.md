# SSPGOpt: planetary gearbox designer

You choose a **motor** and a **gear ratio**. This program works out the best planetary gearbox for them and gives you the numbers for the 3D (CAD) model. No programming is needed: you copy a command, paste it and press Enter.

**Words used on this page**

| Word | Meaning |
|---|---|
| Gear ratio | How much slower, and stronger, the output turns than the motor. 6.5 means the motor turns 6.5 times for one turn of the output |
| SSPG | Single-stage planetary gearbox: a centre gear (sun), small gears around it (planets) and an outer ring gear |
| Module | The size of the gear teeth |
| Terminal | A window where you type commands. On Windows it is also called PowerShell |
| CAD model | The 3D drawing of the gearbox. Here it lives in Onshape, a website |

**Contents**

1. [Install Python](#step-1-install-python)
2. [Download this project](#step-2-download-this-project)
3. [Open a terminal in the project folder](#step-3-open-a-terminal-in-the-project-folder)
4. [Install the two add-ons](#step-4-install-the-two-add-ons)
5. [Design your first gearbox](#step-5-design-your-first-gearbox)
6. [Choose your own motor and ratio](#choose-your-own-motor-and-ratio)
7. [Find your files](#find-your-files)
8. [Update the 3D model in Onshape](#update-the-3d-model-in-onshape-optional) (optional)
9. [Build it](#build-it)
10. [If something goes wrong](#if-something-goes-wrong)

> **Windows or Mac?** Where the two differ, follow the one for your computer. To copy a command, use the copy button at the right of its grey box.

## Step 1: Install Python

Python is the free program that runs this project. You need version 3.9 or newer.

1. Go to <https://www.python.org/downloads/>.
2. Click the download button and open the downloaded file.
3. Follow the installer.
   - **Windows:** if you see a box called **Add python.exe to PATH**, tick it before you continue.

## Step 2: Download this project

1. Go to <https://github.com/kunallrathod/GearBoxAuto>.
2. Click the green **Code** button, then **Download ZIP**.
3. Unzip the downloaded file:
   - **Windows:** right-click it and choose **Extract All**.
   - **Mac:** double-click it.

You now have a folder called `GearBoxAuto-main`. Open it until you can see the file `actOpt.py`. This is the **project folder**.

## Step 3: Open a terminal in the project folder

**Windows**

1. Open the project folder in File Explorer.
2. Right-click an empty space and choose **Open in Terminal**. If you do not see that choice, click the address bar at the top, type `powershell` and press Enter.

**Mac**

1. Open the **Terminal** app (press `Cmd+Space`, type `Terminal`, press Enter).
2. Type `cd` followed by a space. Do not press Enter yet.
3. Drag the project folder from Finder into the Terminal window, then press Enter.

Keep this window open. All the commands below are typed here. If you close it, repeat this step.

## Step 4: Install the two add-ons

You only do this once. Paste the command and press Enter.

**Windows**

```powershell
python -m pip install numpy requests
```

**Mac**

```bash
python3 -m pip install numpy requests
```

Wait until the text stops moving.

## Step 5: Design your first gearbox

This asks for a gearbox with a ratio of 6.5 for the motor `U8_Lite`.

**Windows**

```powershell
python actOpt.py --motor U8_Lite --gb_type sspg --gr 6.5
```

**Mac**

```bash
python3 actOpt.py --motor U8_Lite --gb_type sspg --gr 6.5
```

The answer appears in the same window and includes these lines:

```
Number of teeth: Sun(Ns): 23 , Planet(Np): 52 , Ring(Nr): 127 , Module(m): 0.6 , NumPlanet(n_p): 3
Gear Ratio(GR): 6.521739130434782 : 1
```

This means:

| Part | Value |
|---|---|
| Teeth on the sun (centre) gear | 23 |
| Teeth on each planet gear | 52 |
| Teeth on the ring (outer) gear | 127 |
| Module (tooth size) | 0.6 mm |
| Number of planet gears | 3 |
| Actual gear ratio | about 6.52 |

## Choose your own motor and ratio

Change the words in the command:

| Part of the command | What to put there |
|---|---|
| `--motor U8_Lite` | The name of your motor, from the list below |
| `--gb_type sspg` | Leave it as `sspg`. It is the only gearbox type that works in this project |
| `--gr 6.5` | The gear ratio you want. The result is within 0.05 of it |
| `--material metal` | Optional, add it at the end. It designs steel gears with an aluminium body. Without it you get 3D-printed plastic (PLA) |

### Motors

This gearbox works with **framed outrunner** motors. These are complete motors in their own housing, where the outer shell spins.

| Maker | Motor names |
|---|---|
| T-Motor U series | `U8_Lite`, `U8_Lite_L`, `U8_II`, `U8_II_Lite`, `U8_II_PRO`, `U10_Plus_KV80`, `U10_II` |
| T-Motor MN series | `MN5008_KV170`, `MN6007_II_KV160`, `MN7005_KV115`, `MN8012`, `MN8014`, `MN8017`, `MN1005_V2_KV90` |
| MAD | `MAD_M6C12_KV170`, `MAD_M6C10_KV150`, `MAD_M6C08_KV180`, `MAD_M6C06_KV140`, `MAD_M6C06_V3_KV160`, `MAD_1005_KV90`, `MAD_7005_KV115`, `MAD_8118_KV100`, `MAD_5008_KV170`, `MAD_5010_KV200` |
| Vector | `VT8008_SL_KV90`, `VT8015_SL`, `VT10005_SL`, `VT8020_PRO` |

Type the name exactly as shown, including capital letters and underscores `_`.

### Which ratios work?

Not every ratio is possible, because the gears must fit inside the motor's width. With `U8_Lite`, whole and half numbers from 3 to 7 work. If you see `No feasible solution found`, try a smaller number.

`MN5008_KV170`, `MAD_5008_KV170` and `MAD_5010_KV200` are small motors and need a ratio lower than 6.5.

### Advanced: peak or rated motor values

You can skip this. The gears are normally designed for the motor's strongest (peak) force. To design for its everyday (rated) force instead, open `config_files/motors.json` and change `"rating": "peak"` to `"rating": "rated"`. The rated values for these motors are mostly estimates.

## Find your files

Each successful run saves files inside the project folder.

| File | What it is |
|---|---|
| `results/results_BruteForce_<motor>/SSPG_BRUTEFORCE_MIT_<motor>.csv` | A summary of the design: teeth, gear widths, weight, efficiency, strength and size. Open it with Excel, Numbers or Google Sheets |
| `CADs/SSPG/sspg_equations.txt` | The measurements for the 3D model |
| `CADs/SSPG/sspg_equations_onshape.txt` | The same measurements, in the form sent to Onshape |

`<motor>` stands for the motor name, for example `U8_Lite`. For metal designs the summary's name ends in `_metal.csv`.

**Important:** the next run replaces the two files in `CADs/SSPG`. To keep a design, copy them somewhere else first.

## Update the 3D model in Onshape (optional)

This sends your design to a 3D model online, so the model changes shape by itself. You need an [Onshape](https://www.onshape.com/) account.

Parts A to C are done only once.

### Part A: make your own copy of the model

1. Sign in to Onshape.
2. Open the [main SSPG model](https://cad.onshape.com/documents/8357c47cdbab32abb072fb47/w/40ad82d148b5ab27c0d6fc0e/e/819a90e9ecd2381eab79d327).
3. Make your own copy of it (look for **Copy workspace**), and open your copy.

### Part B: tell the program where your copy is

1. In your copy, click the **Variable Studio** tab at the bottom of the screen.
2. Copy the whole web address from the top of your browser. It should contain `/w/`.
3. In your terminal, open the settings file:

   **Windows**

   ```powershell
   notepad Onshape_extension\onshape_models.json
   ```

   **Mac**

   ```bash
   open -e Onshape_extension/onshape_models.json
   ```

4. Find the line that starts with `"sspg":`. Replace only the web address between the quote marks with yours. Keep the quote marks and the comma.
5. Save (`Ctrl+S` on Windows, `Cmd+S` on Mac) and close.

### Part C: give the program your Onshape keys

An **API key** lets the program change your model for you. It comes as two codes: an access key and a secret key. Treat them like a password.

**Create the keys**

1. In Onshape, click your name in the top right corner.
2. Go to **My account**.
3. Go to **Developer**.
4. Go to **API keys**.
5. Create a new API key. Allow it to read and write your documents.
6. Copy both keys. Keep this page open until you finish the next part, as the secret key may not be shown again.

**Save the keys in a file called `.env`**

**Windows:** run this in your terminal, and click **Yes** when Notepad asks to create the file.

```powershell
notepad Onshape_extension\.env
```

**Mac:** run this in your terminal. A simple text editor opens inside the window.

```bash
nano Onshape_extension/.env
```

Type these two lines, putting your own keys after the `=` signs, with no spaces:

```
ONSHAPE_ACCESS_KEY=your-access-key
ONSHAPE_SECRET_KEY=your-secret-key
```

Then save:

- **Windows:** press `Ctrl+S` and close Notepad.
- **Mac:** press `Ctrl+O`, then `Enter`, then `Ctrl+X`.

The file name is exactly `.env`: it starts with a dot and has no `.txt` at the end. On a Mac, such files are hidden; press `Cmd+Shift+.` in Finder to see them. **Never send this file to anyone or upload it.**

### Part D: send a design

Add `--onshape` to the end of your command.

**Windows**

```powershell
python actOpt.py --motor U8_Lite --gb_type sspg --gr 6.5 --onshape
```

**Mac**

```bash
python3 actOpt.py --motor U8_Lite --gb_type sspg --gr 6.5 --onshape
```

Before changing anything, the program saves a version in Onshape, so you can go back. Afterwards it reports how many values were set, and lists any that were not.

To send the last design again without redesigning:

**Windows**

```powershell
python Onshape_extension/set_values.py --gb_type sspg
```

**Mac**

```bash
python3 Onshape_extension/set_values.py --gb_type sspg
```

## Build it

1. In your Onshape model, export the parts you will 3D print as **STL** files (the file type 3D printers use).
2. Buy the standard bearings shown in the model.

A [weight analysis spreadsheet](https://docs.google.com/spreadsheets/d/1QYUox6946nNlciWFAQ1L-EqQNLNdAT6GV0OtC5uI0eU/edit?usp=sharing) is also available.

## If something goes wrong

| What you see | What to do |
|---|---|
| `python is not recognized`, or the Microsoft Store opens | Python is not set up. Repeat [Step 1](#step-1-install-python) and tick **Add python.exe to PATH**, then open a new terminal |
| `can't open file ... actOpt.py` | The terminal is in the wrong folder. Repeat [Step 3](#step-3-open-a-terminal-in-the-project-folder) |
| `No module named 'numpy'` or `'requests'` | Repeat [Step 4](#step-4-install-the-two-add-ons) |
| `Unknown motor` | Check the spelling against the [motor list](#motors) |
| `No feasible solution found` | Try a smaller gear ratio |
| `Onshape: model not updated` with `401` | The keys are wrong. Redo [Part C](#part-c-give-the-program-your-onshape-keys) |
| `Onshape: model not updated` with `403` | You are not allowed to change that model. Check that [Part B](#part-b-tell-the-program-where-your-copy-is) uses your own copy, and that your key can write |

Long error messages are normal. The **last line** usually says what is wrong.
