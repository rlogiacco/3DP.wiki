### Size
X:`235` Y:`235` Z:`250`

## Scripts
These are my Cura GCode scripts

### Start
```
M140 S{material_bed_temperature} ;Start heating bed
M104 S{material_print_temperature} ;Start heating extruder

M201 X500.00 Y500.00 Z100.00 E5000.00 ;Setup machine max acceleration
M203 X500.00 Y500.00 Z10.00 E50.00 ;Setup machine max feedrate
M204 P500.00 R1000.00 T500.00 ;Setup Print/Retract/Travel acceleration
M205 X8.00 Y8.00 Z0.40 E5.00 ;Setup Jerk

G28 ;Home
G29 J ;Probe UBL mesh 3 point transformation
G1 X0 Y0 F5000.0 ;Move to corner
 
M190 S{material_bed_temperature} ;Wait for bed to reach temp before proceeding
M109 S{material_print_temperature} ;Wait for extruder to reach temp before proceeding

M117 Priming...
G92 E0 ;Reset Extruder
G1 Z2.0 F3000 ;Move Z Axis up
G1 X10.1 Y20 Z0.28 F5000.0 ;Move to start position
G1 X10.1 Y200.0 Z0.28 F1500.0 E15 ;Draw the first line
G1 X10.4 Y200.0 Z0.28 F5000.0 ;Move to side a little
G1 X10.4 Y20 Z0.28 F1500.0 E30 ;Draw the second line
G92 E0 ;Reset Extruder
G1 Z2.0 F3000 E-1 ;Move Z Axis up
```

### Finish
```
G91 ;Relative positioning
G1 E-2 F2700 ;Retract a bit
G1 E-2 Z0.2 F2400 ;Retract and raise Z
G1 X5 Y5 F3000 ;Wipe out
G1 Z10 ;Raise Z more
G90 ;Absolute positionning

G1 X0 Y{machine_depth} ;Present print
M106 S0 ;Turn-off fan
M104 S0 ;Turn-off hotend
M140 S0 ;Turn-off bed

M84 X Y E ;Disable all steppers but Z

M300 S1000 P50 ;beep
M300 S0 P250 ;wait
M300 S1000 P50 ;beep
```
## Materials

|                            | PLA          | PETG         | TPU          |
|---------------------------:|:------------:|:------------:|:------------:|
| Z Offset (_mm)             | 0.00         | 0.12 / 0.16  | 0.00         |
|**speed _(mm/s)_**                                                       |
| print                      | 60           | 60           | 40           |
| perimeters                 | 30           | 30           | 20           |
| 1st layer                  | 30           | 30           | 20           |
| travel                     | 150          | 180          | 150          |
| infill                     | 90           | 60           | 60           |
| **temperature _(°C)_**                                                  |
| nozzle                     | 190-210      | 235-250      | 230-240      |
| bed: glass                 | 60/50        | 70/60        | 60/50        |
| bed: fiberglass/buildtak   | 0/0          | 70/30        | 0/0          |
| **retraction**                                                          |
| lenght (_mm_)              | 4            | 2.5          | 0            |
| speed (_mm/s_)             | 30           | 35           | 0            |
| **cooling**                                                             |
| start                      | 0 %          | 0 %          | 0 %          |
| max (@ layer)              | 100 % (2)    | 50 % (3)     | 100 % (2)    |
| **supports**                                                            |
| Z distance (_mm_)          | 0.12         | 0.2          | 0.16 (*)     |
| X/Y distance (_mm_)        | 0.2          | 0.4          | 0.6          |
| Angle                      | 70 °         | 60 °         | 60°          |

**(*)** Enable support interface to improve surface quality.
## Quality

Based on PLA, adapt accordingly to other materials.

|                   | Standard     | Detailed     | Best         | Fast         | Stupid Fast  | Vase (*)     |
|------------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|
| layer height      | 0.2 _mm_     | 0.16 _mm_    | 0.08 _mm_    | 0.28 _mm_    | 0.32 _mm_    | 0.28 _mm_    |
| top/bottom layers | 3/2          | 6/4          | 10/6         | 3/2          | 3/2          | 2            |
| **speed _(mm/s)_**                                                                                          |
| print             | 60           | 50           | 50           | 60           | 100          | 60           |
| walls             | 30           | 25           | 25           | 30           | 70           | 60           |
| infill            | 90           | 60           | 60           | 100          | 200          | N/A          |
| 1st layer         | 30           | 25           | 25           | 30           | 100          | 30           |
| travel            | 150          | 150          | 120          | 170          | 170          | 170          |
| **acceleration _(mm/s<sup>2</sup>)_**                                                                       |
| print             | 750          | 750          | 600          | 800          | 800          | 600          |
| infill            | 1000         | 750          | 600          | 1500         | 1500         | N/A          |
| travel            | 2500         | 2500         | 2500         | 2500         | 2500         | 2500         |
| **jerk _(mm/s)_**                                                                                           |
| print             | 15           | 15           | 15           | 20           | 20           | 20           |

**(*)** Use post-processing to set nozzle temperature to `+10 °C` and `200%` flow rate starting from the first _non bottom_ layer.

## Advanced

* `M201 X1000 Y1000` (defaults to `X500 Y500 Z100 E5000`)
* `M204 P800 R500 T1500` (defaults to `P800 R500 T800`)