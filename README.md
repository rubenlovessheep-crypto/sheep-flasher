# Sheep Flasher ⚡

A single-file web flasher for ESP32-S3 devices. Flash `.bin` and `.ino.bin` files to your **M5Stack Cardputer / Cardputer-Adv** or **StickS3** straight from your browser. No drivers, no installs, no uploads.

Made by Ruben Sheep 🐑

## Features

- **Runs in the browser.** One `sheep-flasher.html` file, built on [esptool-js](https://github.com/espressif/esptool-js) over Web Serial.
- **Private.** Flashing happens locally. Your files never leave your computer.
- **Multiple files at once.** Drag and drop or pick several `.bin` files.
- **Automatic flash addresses.** The address is detected per file, and you can edit it by hand.
- **Safety checks.** Warns about overlapping files, invalid addresses and files that don't look like an ESP image.
- **Launcher recovery.** One button to get back into Sheep Launcher.
- **Dutch and English** (toggle in the top bar), plus **light, dark and auto** themes. Both choices are remembered.
- **Progress bar and log** for the whole flash.

## Requirements

- A desktop browser with **Web Serial**: **Chrome, Edge or Opera**. Firefox, Safari and mobile browsers are not supported.
- A USB cable that carries data (not charge-only).
- Internet access on first load, because esptool-js is fetched from a CDN (jsDelivr, with unpkg as fallback).

## Usage

1. **Open** `sheep-flasher.html` in Chrome, Edge or Opera. You can host it anywhere (for example GitHub Pages). Web Serial needs a secure context, so use `https://` or `localhost`. Opening it as a plain `file://` page may not work in every browser.
2. **Connect**
   1. Choose your device: *Cardputer / Cardputer-Adv*, *StickS3* or *Other ESP32 device*.
   2. Put the device in download mode:
      - **Cardputer:** hold **G0**, plug in the USB cable, then release G0.
      - **StickS3:** plug in the USB cable and hold the side button (reset) until the green LED flashes.
      - **Other:** usually hold **BOOT** or **G0** while plugging in USB.
   3. Click **Connect** and pick the serial port in the browser dialog.
3. **Choose files.** Select or drop your `.bin` files. Check that the address next to each file is right.
4. **Flash.** Choose your options and click **Flash now**.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| Erase all flash first | off | Wipes the entire flash before writing. Everything on the device is lost. You get a confirmation prompt. |
| Reset after flashing | on | Restarts the device when done. |
| Speed (baud) | 921600 | Choose 460800 or 115200 if flashing is unreliable. |

## Which file goes where

The address is chosen automatically, in this order:

| File | Address |
| --- | --- |
| Merged / complete image (has a partition table at `0x8000`, or "merged" in the name) | `0x0` |
| Bootloader (name contains `bootloader`) | `0x0` |
| Partition table (name contains `partition`) | `0x8000` |
| `boot_app0` | `0xE000` |
| Anything else (a normal app, e.g. `.ino.bin`) | `0x10000` |

- A **`.ino.bin`** is only the app. A **merged `.bin`** is a full image that includes bootloader, partitions and app.
- Addresses must be a multiple of `0x1000` (4 KB), written as hex (`0x10000`) or decimal.
- Files that overlap in flash are blocked until you fix the addresses.

## Back to Sheep Launcher

The **Restore launcher** button erases the boot selection (`otadata`, `0xE000–0xFFFF`), so the device starts in Sheep Launcher again instead of the last flashed app.

This only works with the **Sheep Launcher partition table**. On other layouts it will not do what you expect.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| "This browser does not support Web Serial" | Use Chrome, Edge or Opera on a computer. |
| The port doesn't show up | Re-enter download mode, try another cable or USB port, and make sure the cable carries data. |
| Connecting or flashing fails | Lower the speed to 460800 or 115200 and try again. |
| "This is not an ESP32-S3" note | Your device reports another chip. Cardputer and StickS3 both use an ESP32-S3, so check your device selection. |
| "Does not look like a valid ESP image" | The first byte of the file isn't `0xE9`. Check that it's the right `.bin`. |
| The flasher library doesn't load | You need internet access for the CDN, or the CDN is blocked. |

## Tech notes

- Plain HTML, CSS and JavaScript in one file, with no build step.
- Uses `esptool-js@0.6.0`, loaded as an ES module from jsDelivr (fallback: unpkg).
- Flash settings are kept (`keep`) and data is compressed during writing.
- Browser `localStorage` stores only your theme, language and last selected device.

## Credits

Built by Ruben Sheep. Flashing is powered by [esptool-js](https://github.com/espressif/esptool-js) by Espressif.
