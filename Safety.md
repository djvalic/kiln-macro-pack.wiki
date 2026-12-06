# Safety

Every macro in the pack keeps these rules, and the plugin's tests check
each one.

## During a print

Anything that moves the toolhead, heats or changes the machine refuses
while a print is running or paused, before it sends a single command:
preheat, purge, park, the IFS load, eject, pre-feed and find, the PID and
shaper tunes, the bed soak calibration, the nozzle size, restarting or
switching off the printer, and installing, updating, enabling, disabling
or removing a plugin from the plugins menu.

What stays allowed during a print: the light, light auto, the speaker,
the bed soak on/off switch, a slot's material, auto-refill and the tool map
settings, the IFS stop, the nozzle guard, and cool down (it asks first, see
below).

## Numbers

Every number is checked. A word, an empty value, `nan`, or a slicer
placeholder that wasn't filled in (such as `[nozzle_temperature]`) is an
error with a message. It is never quietly turned into 0. Slots must be
whole numbers from 1 to 4.

## Temperatures

- Nozzle: at most 300 C, or the printer's `max_temp` if that is lower.
- Bed: at most its `max_temp` (130 C on the AD5X).
- Purge and filament loading: at least the temperature the extruder is
  allowed to push filament at (170 C).

## Asking first

Some macros ask in a dialog before they start, because they take a long
time, restart Klipper or the printer, or stop a print:

| Macro | Why it asks |
|---|---|
| `KILN_PID_TUNE` | heats and measures for several minutes |
| `KILN_SHAPER_TUNE` | shakes the toolhead for several minutes |
| `KILN_BED_SOAK_CALIBRATE` | heats and probes for 20 to 35 minutes |
| `KILN_NOZZLE_SIZE` | restarts Klipper |
| `KILN_RESUME_INTERRUPTED` | continues a print, so check the bed first |
| `KILN_CLEAR_INTERRUPTED` | can't be undone |
| `KILN_REBOOT` | restarts the printer |
| `KILN_SHUTDOWN` | switches the printer off |
| `KILN_PLUGINS` | install, update, enable, disable, remove: Klipper restarts; a plugin with root scripts asks twice before it is switched on |
| `KILN_COOLDOWN` | only during a print: the print can't go on cold |

The dialog's button sends the same macro with `CONFIRM=1`. From the
console you can type `CONFIRM=1` yourself to skip the dialog.

## Moving

`KILN_PARK` and `KILN_PURGE` home first if needed, raise the nozzle before
they move sideways (they never lower it), and leave the purge box the way
it went in.

## The IFS

The IFS buttons pass only checked values on (a slot 1 to 4, a material
name made of letters, digits, `+`, `-` and `_`, a colour as `RRGGBB` hex),
so nothing extra can slip into the IFS command. With a plugin that drives
the IFS itself they do nothing.
