[^^](https://github.com/IronAutie/FractalClosedMemory/wiki/DRAWINGS)

[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DRAWINGS)

<code>&nbsp;</code>

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-002-OF-026:-FRACTAL-MARK-AND-SWEEP-EXAMPLE-NEW-POINTER)

#### Composition of Fractal Mark And Sweep Pointer

Bit map of 32-bit machine pointer
|   |   |                 |                 |
|:-----:|:-----:|:---------------:|:---------------:|
| 1 bit | 1 bit | 15 bits | 15 bits |
| T | 0 | SSSSSSSSSSSSSSS | LLLLLLLLLLLLLLL |

Legend of bit map
|        |              |                                       |
|:------:|:------------:|:--------------------------------------|
| Marker | Title        | Description                           |
|   T    | Pointer Type | 0 - Ordinary machine pointer          |
|        |              | 1 - Wrapped (virtual machine) pointer |
| | | |
|   0    |   RESERVED   | Never used |
| | | |
|   S    |    Start     | Index to start sector of allocation   |
| | | |
|   L    |    Length    | Number of sectors in allocation       |
| | | |

