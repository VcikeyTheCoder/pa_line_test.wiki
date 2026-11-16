# Settings

Blue edge: from file. Orange edge: modified. No edge: default.

## Test

| Setting | |
|---|---|
| PA start / end / step | The PA values, one bar each. Default 0 to 0.08 in steps of 0.005 |
| PA for rim, tabs and numbers | PA for everything that isn't a test bar. From the filament if it has one |
| Bar length | Length of each bar, default 90 mm |
| Lines per bar | Lines side by side in each bar, default 3 |
| Base layers under the bars | Solid layers under the bars, default 1. Set 0 to start the PA test on the first layer |
| PA test layers | How many layers of the bars are printed at the test PA, default 2 |
| Slow part at each end | Slow length before and after the fast part, default 20 mm |
| Center X / Y | Where the test goes. Default is the middle of the bed |
| Label object (adaptive bed mesh) | On by default. Adds the test as one object (`EXCLUDE_OBJECT_DEFINE`), so `BED_MESH_CALIBRATE ADAPTIVE=1` or KAMP only probes the test area. Needs `[exclude_object]` in `printer.cfg` |

## Speed and acceleration

- **Fast speed** gives the same flow (mm³/s) as your outer wall: outer wall
  speed × outer wall width, converted to the test line width. Capped so the
  flow stays under max volumetric speed. The page shows the speed it uses.
- **Test acceleration** is your outer wall acceleration (or the default one
  if that's 0), capped at the printer max.
- **Slow speed** is 20 mm/s. The bigger the jump to fast, the easier the
  test is to read.
- The rest (first layer, rim, solid infill, top, travel) only matter for the
  parts around the bars.

## Lines and layers

**Test line width** is 0.6 mm by default and is only changed by you, never by
the file. **Outer wall line width** comes from the file and is used for the
rim, tabs and numbers, and for the flow match above.

**Bar / rim overlap** is how far each line runs into the rim, as a percent of
the test line width. Default 100%, so 0.6 mm lines run 0.6 mm into the rim and
don't come loose at the ends.

Rim and tabs are as tall as base + test layers. The numbers sit on the layer
above. Infill / wall overlap is 30% by default.

## Filament, retraction, printer

Flow ratio, max volumetric speed, temps, fan, retraction, z hop, bed size and
max acceleration all come from the file. The fan is off for the first layers
the same way your filament profile says.
