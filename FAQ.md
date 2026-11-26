# FAQ

**Do I need zmod-compat?**
No. The pack works without it. Some buttons it groups (`LED_ON`, `M600`,
pause at layer) are zmod-compat's and only show while that plugin is on.

**I don't see the groups in Mainsail.**
Mainsail is probably in simple mode, which lists every macro in one panel.
Switch to expert mode: **Settings > Macros**, **Management: Expert**. See
[Fluidd and Mainsail](Fluidd-and-Mainsail).

**I deleted a group and want it back.**
Run `KILN_MACRO_PACK_UI ACTION=remove`, then restart Moonraker (or
switch the pack off and on). The pack then adds everything again, as on
its first start.

**Does the pack change my print start or end?**
No. It doesn't replace any of Kiln OS's macros, and it adds nothing to
your prints. Light auto only watches whether a print is running.

**Why `KILN_` in front of every name?**
So no name can clash with Kiln OS's commands, with zMod's names that
zmod-compat provides, or with your own macros. Fluidd shows a short label
on each button instead.

**`KILN_PID_TUNE` finished. Is the result saved?**
Not yet. Press **Save** in Fluidd or Mainsail, or type `SAVE_CONFIG`.
Klipper restarts and the result goes to `ad5x-tuning.cfg`.

**Can I change the preheat temperatures?**
Yes. Put a `[gcode_macro KILN_PREHEAT]` section in `local.cfg` with your
own `variable_nozzle` and `variable_bed` tables. Copy the two lines from
the pack's `plugin.cfg` and change the numbers. An IFS slot's own
temperature still wins over the table.

**Where do I report a problem?**
On the [issue tracker](https://github.com/djvalic/kiln-macro-pack/issues).
Please say which macro, what you typed or clicked, and what the console
showed.
