https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-2-DIAGRAM-012:-FRACTAL-MARK-AND-SWEEP-INSIDE-ROW-LEFT-HAND-SEARCH-LUT

|     |     |     |     |     |     |     |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Pattern|X|Request|&rarr;|Start|,|Length|
| 00000000 | |  1 |   | 31 |  | 1 |
|          | |  2 |   | 30 |  | 2 | 
|          | | &vellip; | |  &vellip;  |  |  &vellip; |
|          | | 31 |   | 1 |  |  31 | 
|          | | 32 |   | 0 |  |  32 | 
| &vellip; | | | | |
| 80000000 | |  1 |   | 31 |  | 1 |
|          | |  2 |   | 30 |  | 2 | 
|          | | &vellip; | |  &vellip;  |  |  &vellip; |
|          | | 31 |   | 1 |  | 31 | 
|          | | 32 |   | 0 |  |  0 | 
| &vellip; | | | | |
| FFFFFFFF | |  1 |   | 0 |  |  0 |
|          | |  2 |   | 0 |  |  0 | 
|          | | &vellip; | |  &vellip;  |  |  &vellip; |
|          | | 31 |   | 0 |  |  0 | 
|          | | 32 |   | 0 |  |  0 | 