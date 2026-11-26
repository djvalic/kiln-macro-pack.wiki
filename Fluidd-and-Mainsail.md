# Fluidd and Mainsail

Fluidd and Mainsail keep their macro panel settings in Moonraker's
database. The pack adds its groups there once, when it is switched on, and
never replaces what you have.

## Fluidd

Kiln OS already gives Fluidd a few macro categories (Filament, IFS,
Calibration, During print, Light & sound, System). The pack puts its
macros into those when they are there, and adds three of its own: Heat &
cool, Move & park and Maintenance.

- A macro you (or Kiln OS) already placed somewhere stays where it is.
- Each button gets a short label, such as "Preheat" for `KILN_PREHEAT`.
- Buttons that move or heat are greyed out while a print runs. The
  macros refuse in a print anyway, also from the console.

## Mainsail

The pack adds one Mainsail group per pack group, unless you already have a
group with that name (then it leaves yours alone and skips its own).

Mainsail has two macro modes:

- **Simple** (Kiln OS's default): one Macros panel with every macro in it.
  The pack's macros are in that list.
- **Expert**: one panel per group. This is where the pack's groups show.
  To switch: **Settings > Macros**, then set **Management** to **Expert**.

The pack never switches the mode for you. Note that in expert mode
Mainsail only shows macros that are in a group, so Kiln OS's own macros
that the pack doesn't group don't appear on the dashboard there.

In Mainsail's groups, the buttons that move or heat are hidden while a
print runs or is paused.

## Your own changes

- Delete a pack category, group or button, and it doesn't come back, not
  even after an update of the pack. A newer version only adds what is new.
- Rename or edit one, and `KILN_MACRO_PACK_UI ACTION=remove` leaves it in
  place.
- Put your own macros into a pack category or group, and remove leaves
  that category or group too.

## See what the pack did

```
KILN_MACRO_PACK_UI
```

Shows how many categories and groups the pack has in each web interface,
and Mainsail's mode. `ACTION=apply` adds anything still missing (also if
you open Fluidd or Mainsail for the first time after switching the pack
on). `ACTION=remove` takes the pack's groups out again.

After `apply` or `remove`, reload the Fluidd or Mainsail page. A page that
was open before doesn't know about the change and could save its old
settings over it.

## If the settings look different

The pack knows the settings format of Fluidd 1.38 and Mainsail 2.19 (the
versions Kiln OS ships). If a newer Fluidd or Mainsail stores them
differently, the pack leaves them alone, says so in
`KILN_MACRO_PACK_UI`, and the macros still work from the console and the
plain macro list.
