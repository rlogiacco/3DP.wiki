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

The following script uses Ultimaker Cura placeholders

```gcode
M104 S160 T0 ; Start heating nozzle
M190 S{material_bed_temperature} ; Heat bed

G92 E0 ; Reset Extruder
G28 ; Home all axes
G1 Z2.0 F3000; Raise nozzle
G29 A ; Enable UBL
G29 J2 ; Probe for mesh translation
G1 X0.1 Y20 F5000.0 ; Move XY to start position

M109 S{material_print_temperature} T0 ; Heat nozzle

M117 Priming...
G1 Z0.3 F5000.0 ; Move Z to start position
G1 X0.1 Y200.0 Z0.3 F1500.0 E15 ; Draw the first line
G1 X0.4 Y200.0 Z0.3 F5000.0 ; Move to side a little
G1 X0.4 Y20 Z0.3 F1500.0 E30 ; Draw the second line
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
;G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish
M117 Printing...
```

### End

The following script uses Ultimaker Cura placeholders

```gcode
M117 Finishing...
G91 ; Relative positioning
G1 E-2 F2700 ; Retract a bit
G1 E-2 Z0.2 F2400 ; Retract and raise Z
G1 X5 Y5 F3000 ; Wipe out
G1 Z10 ; Raise Z more
G90 ; Absolute positionning

G1 X0 Y{machine_depth} ; Present print
M106 S0 ; Turn-off fan
M104 S0 ; Turn-off hotend
M140 S0 ; Turn-off bed

M84 X Y E ; Disable all steppers but Z

M117
M300 S1000 P100 ; Beep
M300 S0 P250 ; Wait
M300 S1000 P100 ; Beep
```
