# Kiln macro pack

The macro pack is a Kiln OS plugin for the Flashforge AD5X. It gives
Fluidd and Mainsail one-click buttons for everyday jobs: the chamber light,
preheating, cooling down, purging, parking, the IFS, calibration, the
camera, a plugins menu and a few settings that used to need the touch
screen or the console.

It adds 33 macros of its own (all starting with `KILN_`) and puts them,
together with the useful macros Kiln OS already has, into groups in the
macro panels. Every one of them checks what you give it and refuses what
could hurt the printer: see [Safety](Safety).

You need Kiln OS v1.0.1 or newer (plugin API 1.12).

## The groups

| Group | Page |
|---|---|
| Light & sound | [Light and Sound](Light-and-Sound) |
| Heat & cool | [Heat and Cool](Heat-and-Cool) |
| Filament, IFS | [Filament and IFS](Filament-and-IFS) |
| Move & park | [Move and Park](Move-and-Park) |
| Calibration | [Calibration](Calibration) |
| Maintenance | [Maintenance](Maintenance) |
| Plugins | [Plugins](Plugins) |
| During print | [During Print](During-Print) |
| Camera | [Camera](Camera) |

## Install

On the touch screen: **Settings > Plugins**, find **Macro pack** in the
catalog, tap **Install**, then switch it on.

Or from the Fluidd or Mainsail console:

```
INSTALL_PLUGIN NAME=macro-pack ENABLE=1
```

Klipper and Moonraker restart once (that takes under a minute). Reload the
Fluidd or Mainsail page afterwards. The groups show up in Fluidd's Macros
panel at once. Mainsail shows them in its expert mode: see
[Fluidd and Mainsail](Fluidd-and-Mainsail).

Updates come through Fluidd's or Mainsail's update screen, like Kiln OS's
other plugins, or through the pack's own [plugins menu](Plugins)
(`KILN_PLUGINS`).

## Remove it cleanly

1. Take the pack's groups out of the macro panels:

   ```
   KILN_MACRO_PACK_UI ACTION=remove
   ```

   This removes only what the pack added and you haven't changed since.
   Your own categories and groups, and the ones you renamed or edited,
   stay.
2. Switch the pack off, or delete it:

   ```
   PLUGIN_DISABLE NAME=macro-pack
   REMOVE_PLUGIN NAME=macro-pack
   ```

If you skip step 1, nothing breaks: the empty groups aren't drawn in the
macro panels. They only show up as empty entries in the macro settings,
where you can delete them by hand.

## More

- [Fluidd and Mainsail](Fluidd-and-Mainsail): how the groups are added,
  and what happens to your own arrangement.
- [Safety](Safety): what every macro checks.
- [FAQ](FAQ)

Problems and ideas: the [issue tracker](https://github.com/djvalic/kiln-macro-pack/issues).
