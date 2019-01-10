## Nozzle change
1. Warm up the heat block (eq. `160C`)
1. Unscrew the old nozzle
1. Wait for cool down
1. Screw the new nozzle in without tightening
1. Warm up the heat block (eq. `160C`)
1. Tighten the nozzle
1. Print the `flow.gcode` test cube
1. Adjust filament flow in slicer's settings

## Fan, cooling vent, heater block and thermistor change

1. Install any of the replacements
1. Home printer's head
1. Locate the nozzle in the middle of the print bed
1. Run cooling fan at maximum speed (eq. `M106 P0 S255`)
1. Run PID autotuning (eq. `M303 E0 S200 U`)
1. Store the new settings in EEPROM (`M500`)

## Extruder gear change
1. Move extruder in a park position (eq. `G27 P0`)
1. Warm up the nozzle (eq. `M104 S200`)
1. Mark `120mm` of filament from the extruder inlet
1. Extrude `100mm` of filament  (eq. `G1 E100`)
1. Measure the remaining filament
1. Obtain current e-steps (eq. `M503`)
1. Subtract the remaining filament from 120mm (eq. remaing is 18mm than extruded was 102mm)
1. Apply formula _desired length / measured length * current e-steps = new e-steps_
1. Push the new e-steps value (eq. `M92 E<e-steps>`)
1. Store the new settings in EEPROM (`M500`)
