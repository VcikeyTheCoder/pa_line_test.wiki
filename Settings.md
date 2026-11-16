# Settings

Blue edge: from file. Orange edge: modified. No edge: default.

## Test

| Setting | |
|---|---|
| PA start / end / step | The PA values, one bar each. Default 0 to 0.08 in steps of 0.005 |
| PA for rim, tabs and numbers | PA for everything that isn't a test bar. From the filament if it has one |
| Bar length | Length of each bar, default 90 mm |
| Slow part at each end | Slow length before and after the fast part, default 20 mm |
| Center X / Y | Where the test goes. Default is the middle of the bed |
| Label object (adaptive bed mesh) | On by default. Adds the test as one object (`EXCLUDE_OBJECT_DEFINE`), so `BED_MESH_CALIBRATE ADAPTIVE=1` or KAMP only probes the test area. Needs `[exclude_object]` in `printer.cfg` |

## Speed and acceleration

- **Fast speed** is your outer wall speed, capped so the flow stays under
  max volumetric speed. The page shows the speed it actually uses.
- **Test acceleration** is your outer wall acceleration (or the default one
  if that's 0), capped at the printer max.
- **Slow speed** is 20 mm/s. The bigger the jump to fast, the easier the
  test is to read.
- The rest (first layer, rim, solid infill, top, travel) only matter for the
  parts around the bars.

## Lines and layers

Line width comes from the outer wall line width. The test is 4 layers: rim,
tabs and bars are 3 layers, the numbers sit on layer 4. Infill / wall overlap
is 30% by default.

## Filament, retraction, printer

Flow ratio, max volumetric speed, temps, fan, retraction, z hop, bed size and
max acceleration all come from the file. The fan is off for the first layers
the same way your filament profile says.
