## Tuning

### Extruder steps
Mark a specific length of filament then extrude it and measure the remaining non extruded filament.
The formula is _desired length / measured length * current e-steps = new e-steps_

`M92 E<e-steps>`

### Flow multiplier
Print a cube without top or bottom faces of a specific thickness (0.5mm) then measure the wall thickness.

The formula is _desired thickness / measured thickness * current e-multiplier = new e-multiplier_

## Scripts
Slicers customization scripts

### Start

```gcode
G21 ;metric values
G28 X Y ;home X and Y axes
G28 Z ;home Z axis
M420 S1 ;load bed mesh, if available: replace with G29 if mesh doesn't get stored to EEPROM
G90 ;absolute positioning
M82 ;set extruder to absolute mode
M107 ;start with the fan off
G1 F3000 Z10.0 ;move Z axis up 10mm
G92 E0 ;zero the extruded length
G1 F200 E3 ;extrude 3mm of feed stock
G92 E0 ;zero the extruded length again
```

### End

```gcode
M104 S0 ;extruder heater off
M140 S0 ;heated bed heater off
M220 S100 ;reset speed factor to 100%
M221 S100 ;reset extrude factor to 100%
G91 ;set coordinates to relative
G1 F1800 E-3 ;retract filament 3 mm to prevent oozing
G1 F3000 Z+5 E-5 ;move Z axis up and retract more
G90 ;absolute positioning
; cura {machine_depth} - slic3r [bed_shape_2]
G1 F6000 X0 Y{machine_depth} ;move bed to the front for easy print removal
M84 ;disable steppers
M300 S1000 P50 ;beep
M300 S0 P250 ;wait
M300 S1000 P50 ;beep
```
