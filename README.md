# Klipper-Marlinized-LCD

I upgraded my 2012 Orca 4.1 printer to Klipper. Klipper is awesome, but its
stock LCD support is pretty bare-bones, and I wanted to keep operating,
maintaining, and troubleshooting the printer right from the screen the way I
used to on Marlin.

So I built a Marlin-style menu for the MKS MINI 12864 (plus a handful of small
Klipper patches) that brings real day-to-day control back to the LCD: starting,
pausing, resuming, and stopping prints (with confirmation screens), homing and
moving axes, even before homing, with a cold-extrude toggle for atomic pulls,
filament changes, temperature and preheat controls, live tuning (speed, flow,
fan, and Z babystepping), pressure advance and motion limits, restarting
Klipper or the firmware, a hardware STOP button (short press to halt, hold 2
seconds to restart), and Klipper errors and shutdown reasons shown right on the
display.

The Android phone host that runs this printer is in
[Klipper-Ondroid](https://github.com/motymen/Klipper-Ondroid).

## Hardware
- Printer: Orca 4.1, cartesian, 210 x 220 x 167 mm
- Board: Arduino Mega 2560 + RAMPS 1.4 (EFB), Klipper firmware built for `atmega2560` @ 16 MHz
- Drivers: TMC2130 in SPI mode on X, Y, Z, E0
- Display: MKS MINI 12864 (uc1701) with rotary encoder and STOP (kill) button
- Host: Samsung Galaxy S10 running a Debian chroot (`/dev/printer` = the Mega's serial port)

## Files
| File | Purpose |
|---|---|
| `printer.cfg` | Hardware, drivers, heaters, display, STOP button, includes |
| `orca_pause.cfg` | PAUSE / RESUME behaviour |
| `orca_macros.cfg` | STOP_PARK, PREHEAT, COOLDOWN, M600, LCD move macros, STOP button short/long press |
| `lcd/lcd_marlin.cfg` | Marlin-style status screen and menus; "Print from Media" lists the `gcodes` files with Print/Back confirmation |
| `moonraker.conf` | Moonraker (no systemd, mDNS name `klipp01`) |

`printer.cfg` also includes `mainsail.cfg`, which is **not** in this repo: on the
printer it is a symlink to the upstream
[mainsail-config](https://github.com/mainsail-crew/mainsail-config) `client.cfg`.

## Required Klipper patches
This config uses options that stock Klipper v0.14.0 does not have. Each patch
is one commit on its own branch of
[motymen/klipper](https://github.com/motymen/klipper) (based on v0.14.0):

| Branch | Used by |
|---|---|
| [`pr/gcode-button-shutdown-restart`](https://github.com/motymen/klipper/tree/pr/gcode-button-shutdown-restart) | `[gcode_button kill_button] shutdown_restart_time: 2` (2 s hold restarts a shut-down MCU) |
| [`pr/display-shutdown-reason`](https://github.com/motymen/klipper/tree/pr/display-shutdown-reason) | `[display] show_shutdown_reason: True`, `shutdown_hint: Hold STOP 2s` |
| [`pr/display-gcode-errors`](https://github.com/motymen/klipper/tree/pr/display-gcode-errors) | `[display] show_gcode_errors: True`, `gcode_error_match`, `gcode_error_time` |
| [`pr/menu-status-line`](https://github.com/motymen/klipper/tree/pr/menu-status-line) | keeps menu status text from overwriting the `>..` marker |
| [`pr/menu-vsdlist-confirm`](https://github.com/motymen/klipper/tree/pr/menu-vsdlist-confirm) | `vsdlist` option `confirm: True` (Print / Back screen) |

On stock Klipper, remove those options or Klipper will refuse to start with an
"unknown option" error.

## Deploy
1. Install the patched Klipper (see above) and mainsail-config.
2. Copy the files into `~/printer_data/config/`, keeping `lcd/`.
3. Make sure `~/printer_data/config/mainsail.cfg` points at mainsail-config's `client.cfg`.
4. Restart Klipper and Moonraker.
