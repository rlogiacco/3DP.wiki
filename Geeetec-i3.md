### Size
X:`200` Y:`200` Z:`200`

### Start G-code
```
G21 ;metric values
G90 ;absolute positioning
M82 ;set extruder to absolute mode
M107 ;start with the fan off
G28 ;home all axis
G1 Z15.0 F9000 ;move Z axis up 15mm
G92 E0 ;zero the extruded length
G1 F200 E3 ;extrude 3mm of feed stock
G92 E0 ;zero the extruded length again
M117 Printing... ;put printing message on LCD screen
```

### End G-code
```
M104 S0 ;extruder heater off
M140 S0 ;heated bed heater off
M220 S100 ;reset speed factor to default (100%)
M221 S100 ;reset extrude factor to default (100%)
G91 ;relative positioning
G1 E-1 F300  ;retract the filament a bit before lifting the nozzle, to release some of the pressure
G1 Z+0.5 E-5 F9000 ;move Z up a bit and retract filament even more
G90 ;absolute positioning
G1 X0 Y{machine_depth} F6000 ;move bed to the front
M84 ;disable steppers
M300 S1000 P50 ;beep
M300 S0 P250 ;wait
M300 S1000 P50 ;beep
```