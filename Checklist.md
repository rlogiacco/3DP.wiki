## Nozzle change
1. Warm up the heat block (eq. `M104 S160`)
1. Unscrew the old nozzle
1. Wait for cool down (eq. `M104 S10`)
1. Screw the new nozzle in without tightening
1. Warm up the heat block (eq. `M104 S160`)
1. Tighten the nozzle
1. Print the `flow.gcode` test cube
1. Adjust filament flow in slicer's settings

## Fan, cooling vent, heater block and thermistor change

1. Install any of the replacements
1. Home printer's head (eq. `G28`)
1. Locate the nozzle in the middle of the print bed (eq. `G1 X100 Y100 Z10`) and 2mm from bed (eq. `G1 Z2`)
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
1. Subtract the remaining filament from 120mm (eq. remaining is 18mm than extruded was 102mm)
1. Apply formula _desired length / measured length * current e-steps = new e-steps_
1. Push the new e-steps value (eq. `M92 E<e-steps>`)
1. Store the new settings in EEPROM (`M500`)

## BLTouch calibration
1. Level the bed manually
1. Home all axis (`G28`)
1. Position in the bed center (eq. `G0 X110 Y110 Z5`) and at bed height (eq. `G1 Z0`)
1. Reset the probe Z offset (`M851 Z0`)
1. Probe the Z height (`G30`)
1. Use the **negated** result as new Z offset value (eq. `M851 Z-1.02`)
1. Store the new setting in EEPROM (`M500`)