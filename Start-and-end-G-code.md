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
- every other setting from your file

Open **What gets sent** under each box to see the result.

If a placeholder can't be filled it stays as it is and the checks show an
error. Edit it by hand.

If the start G-code doesn't heat the nozzle or bed itself, the test heats
them first (same as Orca).
