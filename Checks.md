# Checks

The page checks your settings before you print. **Error**: the test won't
work as set. **Warning**: something is unusual. **Info**: just a note.

It looks at:

- firmware is Klipper
- PA range and number of bars
- fast speed against max volumetric speed and printer max speed
- acceleration against printer max, and if the line actually reaches full
  speed in the fast part
- the test fits on the bed
- line width and layer height for your nozzle
- flow ratio and filament diameter
- temperatures for the filament type
- retraction length and speeds, z hop
- start G-code: placeholders it couldn't fill, no homing, absolute extrusion
- end G-code that's empty (heaters would stay on)

Max acceleration in Orca is often left at the default. If your
`printer.cfg` has a lower `max_accel`, put that in **Printer > Max
acceleration**.
