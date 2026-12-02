# Flickerflow

Flickerflow is a Windows desktop application that automates flicker measurements made with the **Flickertool** program. It controls a small RP2350-based range-switching board over USB, reads the Flickertool window with OCR, saves every measurement together with its parameters, and builds a report from the saved results.

- **Range check**: finds a gain (1 / 10 / 100 / 1000) at which the displayed voltage (*act. Level*) is in the target range.
- **Save data**: captures the Flickertool window, reads the result with OCR, validates it, and stores the screenshot and a row in a CSV table.
- **Report**: builds an Excel (`.xlsx`) or `.csv` report from the saved screenshots.

---

## Table of contents

1. [Features](#features)
2. [Requirements](#requirements)
3. [Installation](#installation)
4. [Quick start](#quick-start)
5. [Keyboard shortcuts](#keyboard-shortcuts)
6. [Folder structure](#folder-structure)
7. [Settings](#settings)
8. [Firmware](#firmware)
9. [Troubleshooting](#troubleshooting)
10. [Known limitations](#known-limitations)
11. [Possible improvements](#possible-improvements)
12. [Documentation](#documentation)
13. [License](#license)
14. [Author](#author)

---

## Features

**Range check**
- Sends `UP` / `DOWN` commands to the board and reads *act. Level* after each step until it is inside the **target range** (default 5.0 to 9.0 V).
- Accepts the best possible state inside the **allowed range** (default 1.0 to 9.0 V) when the target cannot be reached.
- Undoes steps that make the result worse and reports the final relay position.
- **Switch lock**: while a range check runs, the board ignores its physical switch. The firmware releases the lock by itself after 30 s without commands, so a crash or a pulled cable can never leave the board locked.
- Can be stopped at any time (the relay is returned to its initial state).

**Save data**
- Captures the Flickertool window (`PrintWindow`, with a `BitBlt` fallback) and reads it with Tesseract OCR.
- Checks that *act. Level* is inside the allowed range and that the selected measurement type (PstLM / SVM / FFT) matches what is on the screen.
- Saves the screenshot as, for example, `50mA_45V_MOD0_DL100%_PstLM.png`, never overwriting an existing file.
- Writes the measurement data **inside the PNG** (a `Flickerflow` text chunk), so the report does not depend on file names or on the CSV.
- Appends a row to `Data\measurements.csv`. If the file is open in Excel, the row can go to `Data\measurements_pending.csv` instead.
- *Undo* removes the last saved row and image.

**Report**
- Builds a report from all saved screenshots into `.xlsx` or `.csv`.
- Older images without embedded data can optionally be read from their file name and by OCR.

**Settings**
- Target and allowed voltage range, wait time, COM port, baud rate, window title, CSV export format.
- Several named sets of currents and voltages (`Data\Variables\*.json`), with Import, Export and *New from template*.
- **Firmware flashing from the application** (see [Firmware](#firmware)).

---

## Requirements

| Item | Requirement |
|------|-------------|
| Operating system | Windows (uses `pywin32`) |
| Python | 3.15, 64-bit |
| OCR | [Tesseract](https://github.com/UB-Mannheim/tesseract/wiki) (UB Mannheim build, 64-bit) |
| Measurement program | Flickertool, running on the same computer |
| Hardware | Raspberry Pi Pico 2 / RP2350 board with the Flickerflow firmware and a USB **data** cable |

Python libraries (installed automatically from `requirements.txt`): `pywin32`, `pillow`, `psutil`, `customtkinter`, `pyserial`, `openpyxl`.

---

## Installation

1. Clone or download this repository.
2. Run **`Install.bat`**. It will:
   - find Python 3.15 (or install the bundled installer from `setup\python\` for the current user, no administrator rights needed),
   - create a virtual environment in `venv\`,
   - install the libraries (offline from `setup\wheels\` if present, otherwise from the internet),
   - create shortcuts.
3. Install Tesseract in one of these ways:
   - run **`Get_Tesseract.bat`** (it reuses an existing installation or downloads the installer), or
   - copy a Tesseract folder (containing `tesseract.exe`) into `Tesseract\` next to `app\`, or
   - install it normally; the default locations are searched automatically.
4. Start the program with **`Run.bat`** or the desktop shortcut.

To create an offline installation package for another computer, run `Build_package.bat`.

---

## Quick start

1. Connect the board over USB and open Flickertool. The program connects to the board automatically.
2. Click **✎** next to *Iout* and *Vout* and enter the currents and voltages (names and values). An empty value means "not set".
3. Choose *MOD*, *Measurement type* and *Dimming level*.
4. Click **Range check**. Confirm that no measurement is in progress. Wait for *Ideal range found* (or *Best possible range*).
5. Start the measurement in Flickertool, and when it finishes, click **Save data**.
6. Repeat for other parameters. Click **Report** when done.

The console at the bottom of the window shows everything the program does. It also accepts commands: `UP`, `DOWN`, `1` / `10` / `100` / `1000`, `ports`, `connect [COM]`, `disconnect`, `/commands`, `/log`.

---

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+R` | Range check (only when nothing else is running) |
| `Ctrl+S` | Save data |
| `Esc` | Stop the range check or the report |
| `Ctrl+S` (in the ✎ dialogs) | Save all and close |
| `Ctrl+Left` / `Ctrl+Right` (Vout dialog) | Previous / next current |
| `Ctrl+1` ... `Ctrl+0` (Vout dialog) | Current 1 to 10 |
| `Ctrl+S` (in Settings) | Save the page that is shown |

---

## Folder structure

```
Flickerflow\
├── app\                 application code (*.py)
├── Config\              settings.json, ui_state.json
├── Data\
│   ├── measurements.csv
│   ├── measurements_pending.csv
│   └── Variables\       default.json, blank_template.json, your own sets
├── Screenshots\         saved screenshots (with embedded data)
├── temp\
│   ├── raw\             temporary captures
│   └── range_check\     the last 50 range check snapshots + OCR text
├── Logs\                flickerflow.log (rotating)
├── Reports\             generated reports
├── firmware\Source\     .uf2 / .hex / .elf files and firmware source
├── tools\               maintenance scripts
├── Tesseract\           (optional) portable Tesseract
├── Install.bat  Run.bat  Get_Tesseract.bat  Build_package.bat
└── requirements.txt
```

---

## Settings

| Setting | Default |
|---------|---------|
| Target range | 5.0 to 9.0 V |
| Allowed range | 1.0 to 9.0 V |
| Wait after a range change | 3.0 s |
| Maximum steps per search | 3 |
| COM port / baud rate | COM5 / 115200 (the Pico is found automatically if the port changes) |
| Flickertool window title / process | `Flickertool Application` / `Flickertool` |

Settings are stored in `Config\settings.json`. The measurements table always uses a comma separator and a period as the decimal character; the CSV *report* export can be switched to the Serbian Excel format (semicolon and comma).

---

## Firmware

The firmware is in `main.c` (Pico SDK, board `pico2`, project name `main`). It drives:

- a **74HC238** decoder that switches four photo relays (gain 1, 10, 100, 1000): A = GPIO18, B = GPIO19, enable = GPIO20,
- a 4-position **range switch** on GP2 to GP5,
- a 0.96" **ST7735S LCD** on SPI1 that shows the current gain.

The relays and the switch work even without a USB connection.

### Serial protocol (USB CDC, 115200 baud, text lines)

| Command | Reply | Meaning |
|---------|-------|---------|
| `UP` / `DOWN` | `OK UP n` / `OK DOWN n`, or `ERR UP MAX n` / `ERR DOWN MIN n` | One step up or down |
| `GET` | `OK RANGE n` | Current gain |
| `1` / `10` / `100` / `1000` | `OK JUMP n` | Direct jump (also allowed while locked) |
| `LOCK 1` / `LOCK 0` | `OK LOCK ON` / `OK LOCK OFF` | Ignore / use the physical switch |

Messages sent by the board on its own: `ENC n (GPx)` (switch moved), `LOCKED_ENC n (GPx)` (switch moved while locked), `UNLOCK_AUTO` (lock released by timeout).

### Building

Use the Raspberry Pi Pico extension for VS Code, or CMake with the Pico SDK. Copy the resulting `main.uf2` (or `.hex` / `.elf`) into `firmware\Source\`.

The firmware must have USB stdio enabled (`pico_enable_stdio_usb(main 1)`, already set in `CMakeLists.txt`).

### Flashing from the application

*Settings > Microcontroller > Firmware (USB)*: choose a file and click **Flash to board**. The program:

1. checks that the file is a valid image for RP2350 (`.hex` and `.elf` are first converted to a temporary `.uf2`; the original is not changed),
2. restarts the board into BOOTSEL mode by opening its serial port at 1200 baud (the BOOT button is not needed),
3. copies the file to the `RP2350` drive,
4. waits for the board to restart and reconnects.

Windows may open an Explorer window for the BOOTSEL drive; it can be ignored. If the board does not enter BOOTSEL mode, hold the BOOT button while plugging in the USB cable and try again.

---

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| *Flickertool window not found* | Flickertool is running and visible; check the window title and process name in Settings > Advanced; the console lists visible windows. |
| *Tesseract was not found* | Run `Get_Tesseract.bat`, or copy Tesseract to `Tesseract\`, or set `tesseract_path` in `Config\settings.json`. |
| *act. Level not found* | The Flickertool window must be fully displayed. Look at the last files in `temp\range_check\` to see what OCR saw. |
| Board not connected | Use a USB **data** cable; type `ports` in the console; close other programs that use the COM port (e.g. the VS Code serial monitor). |
| Table is busy | `measurements.csv` is open in Excel. Close it and retry, or let the row go to the pending file. |
| Details of any error | `Logs\flickerflow.log` (console command `/log`). |

---

## Known limitations

- Windows only; tested with a single type of board and setup.
- OCR depends on the Flickertool layout and on the window being fully visible. Reading takes a few seconds per snapshot.
- The program cannot know whether a measurement is in progress, so it asks the user before changing the range.
- `.hex` files carry no chip information, so ARM (Secure) is assumed when converting them to `.uf2`.

---

## Possible improvements

- **Automatic detection of an active measurement.** Instead of asking the user "Is a measurement in progress?", the software could detect it from the Flickertool window (for example, from the results table or the progress state) and block range changes by itself. This would also make *Save data* safer, because it could wait until the measurement is finished.
- **Faster range check.** Reading *act. Level* currently takes several seconds because the whole window is read, with repeated zoomed readings when needed. The process can be optimized so that reading finishes earlier: remember the position of the *act. Level* text and read only a small crop first, accept a value as soon as two readings agree, and shorten the wait after a range change by detecting when the value has settled.
- **Measurement log driven by a measurement plan.** If a measurement plan exists (a list of current / voltage / MOD / dimming / type combinations), the program could keep a measurement journal: which planned points are done, which are missing, and which failed. This is also the basis for a **batch mode** that walks through the plan automatically.
- Smaller ideas: no pop-up after saving (status line plus Undo), automatic selection of the next Vout after saving, a save counter per session, a small cleanup tool for saved screenshots, reports and logs.

---

## Documentation

A full user and technical manual (Word document) is available in [`docs/`](docs/). *(Add the file there, or remove this section if the manual is not published.)*

---

## License

This project is released under the [MIT License](LICENSE).

Tesseract OCR is a separate program under the Apache 2.0 license and is not part of this repository.

---

## Author

Copyright (c) 2026 **Aleksa Lepović**
