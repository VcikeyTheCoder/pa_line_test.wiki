# Start and end G-code

Your start and end G-code come from the file, with Orca placeholders filled
in from the settings on the page, like:

```
PRINT_START BED=[bed_temperature_initial_layer_single] HOTEND={first_layer_temperature[0]}
```

It handles `{...}`, `[...]`, `{if}` / `{elsif}` / `{else}` / `{endif}`, lists
like `[0]`, and maths. Things it fills in for the test:

- temperatures, from the filament settings on the page
- `first_layer_print_min` / `max` and `adaptive_bed_mesh_min` / `max`: the
  test area, so adaptive mesh only probes where it prints
- `total_layer_count`: 4

For Klipper's own adaptive mesh (`BED_MESH_CALIBRATE ADAPTIVE=1`) or KAMP,
the test is written as one labelled object, the same way Orca does it. See
**Label object** in [Settings](Settings).
- every other setting from your file

Open **Output** under each box to see the result.

Unknown placeholders are left as they are and show up as an error in the
checks. Edit them by hand.

If the start G-code doesn't heat the nozzle or bed itself, the test heats
them first (same as Orca).
