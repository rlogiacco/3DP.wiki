### Size
X:`235` Y:`235` Z:`250`

Start and stop scripts [here](https://github.com/rlogiacco/3DP/wiki#scripts).

A custom printer definition for Cura 4.0 is available [here](https://github.com/rlogiacco/3DP/blob/master/cura/definitions/creality_ender3_better.def.json): to install it just 
1. copy the file `creality_ender3_better.def.json` into `<home folder>\AppData\Roaming\cura\4.0\definitions` 
2. copy the folder `variants` into `<home folder>\AppData\Roaming\cura\4.0` (it should already contains an empty `variants` folder) 
3. restart Cura
4. create a new printer using the new template `Creality Ender-3 Better`.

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
| lenght (_mm_)              | 4            | 2            | 0            |
| speed (_mm/s_)             | 30           | 25           | 0            |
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