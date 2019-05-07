### Size
X:`235` Y:`235` Z:`250`

Start and stop scripts [here](https://github.com/rlogiacco/3DP/wiki#scripts).

[[ender 3.png|alt=settings]]

## Materials

|                            | PLA          | PETG         | TPU          |
|---------------------------:|:------------:|:------------:|:------------:|
| Z Offset                   | 0.00 _mm_    | 0.12 _mm_    |              |
|**speed _(mm/s)_**                                                       |
| print                      | 60           | 60           |              |
| perimeters                 | 30           | 40           |              |
| 1st layer                  | 30           | 40           |              |
| travel                     | 150          | 180          |              |
| infill                     | 90           | 60           |              |
| **temperature _(°C)_**                                                  |
| nozzle                     | 190-210      | 240-255      |              |
| bed: glass                 | 60/50        | 70/60        |              |
| bed: fiberglass/buildtak   | 0/0          | 70/30        |              |
| **retraction**                                                          |
| lenght                     | 4 _mm_       | 4 _mm_       |              |
| speed                      | 40 _mm/s_    | 60 _mm/s_    |              |
| **cooling**                                                             |
| start                      | 0 %          | 0 %          |              |
| max (@ layer)              | 100 % (2)    | 100 % (3)    |              |
| **supports**                                                            |
| Z distance                 | 0.12 _mm_    | 0.12 _mm_    |              |
| X/Y distance               | 0.2 _mm_     | 0.4 _mm_     |              |
| Angle                      | 70 °         | 60 °         |              |

## Quality

Based on PLA, adapt accordingly to other materials.

|                   | Standard     | Detailed     | Best         | Fast         | Stupid Fast  | Vase         |
|------------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|
| layer height      | 0.2 _mm_     | 0.16 _mm_    | 0.08 _mm_    | 0.28 _mm_    | 0.32 _mm_    | 0.28 _mm_    |
| top/bottom layers | 3/2          | 6/4          | 10/6         | 3/2          | 3/2          | 2            |
| flow              |              |              |              |              |              | 125%         |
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