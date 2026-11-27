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

The pack does the same in Mainsail, so both show the same list. From
Kiln OS v1.0.2, Kiln OS gives Mainsail the same groups as Fluidd's
categories; the pack puts its macros into those and adds Heat & cool,
Move & park and Maintenance, just as in Fluidd.

- A macro that is already in a group (or hidden) stays where it is.
- A group of its own isn't made when you already have a group with that
  name, or when all its macros are placed already.
- Buttons that move or heat are hidden while a print runs or is paused
  (Mainsail can't grey them out).
- Mainsail shows the macro's name on the button, not Fluidd's short
  label, and sorts the groups by name.

On Kiln OS v1.0.1 and older, Mainsail has no Kiln OS groups: the pack
makes all its groups itself.

Mainsail has two macro modes: **Simple**, one Macros panel with every
macro in it, and **Expert**, one panel per group. Kiln OS v1.0.2 and
newer start Mainsail in expert mode; on older versions switch it in
**Settings > Macros**, **Management**: **Expert**. The pack never switches
the mode for you.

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
