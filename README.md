# Matrices

CircuitPython project for driving an RGB LED matrix with an Adafruit MatrixPortal-compatible board. It pulls a rotating set of quotes and colors from Adafruit IO feeds and scrolls them across the display, refreshing from the feeds on a timer.

## Hardware

- Adafruit Metro M4 Express AirLift Lite (SAMD51) — see [boot_out.txt](boot_out.txt)
- RGB LED matrix panel (HUB75-style, driven via `adafruit_matrixportal`)
- ESP32 AirLift co-processor for WiFi

## How it works

`code.py`:

1. Initializes the matrix via `MatrixPortal` and sets up two text layers — one scrolling, one static (used for status messages like `PAM!` while updating).
2. On boot, calls `update_data()` to pull two Adafruit IO feeds:
   - `sign-quotes.signtext` — list of quote strings
   - `sign-quotes.signcolor` — list of hex color values
3. Loops forever, picking a random quote/color pair (avoiding immediate repeats), scrolling it across the display.
4. Every `UPDATE_DELAY` seconds (default 600 / 10 minutes), re-fetches the feeds so new quotes/colors can be pushed without re-flashing the board.

## Setup

1. Flash the board with [CircuitPython](https://circuitpython.org/) (this project was built against 7.1.1).
2. Copy the contents of [`lib/`](lib) to the board's `lib/` folder. Note the bundle here is partial — you'll also need the following from the [Adafruit CircuitPython Library Bundle](https://circuitpython.org/libraries) matching your CircuitPython version:
   - `adafruit_matrixportal`
   - `adafruit_esp32spi`
   - `adafruit_display_text`
   - `adafruit_io`
3. Create a `secrets.py` file on the board with your WiFi and Adafruit IO credentials:
   ```python
   secrets = {
       "ssid": "your-wifi-ssid",
       "password": "your-wifi-password",
       "aio_username": "your-adafruit-io-username",
       "aio_key": "your-adafruit-io-key",
   }
   ```
   **Do not commit this file** — add it to `.gitignore`.
4. In Adafruit IO, create the two feeds referenced in `code.py` (`sign-quotes.signtext` and `sign-quotes.signcolor`) and populate them with at least one quote and one color each.
5. Copy `code.py` to the board. It will run automatically on boot.

## Repo structure

| Path | Description |
|---|---|
| [code.py](code.py) | Main CircuitPython application |
| [boot_out.txt](boot_out.txt) | Board/CircuitPython version info reported at boot |
| [lib/](lib) | CircuitPython libraries copied to the device |
| [Adafruit_ADXL345/](Adafruit_ADXL345) | Adafruit ADXL345 accelerometer driver (Arduino library, vendored for reference/future use) |

## License

No license specified. Vendored libraries under `lib/` and `Adafruit_ADXL345/` retain their own upstream licenses (see their respective `LICENSE`/`license.txt` files).
