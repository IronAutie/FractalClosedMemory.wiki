#### Figure A:  Maximum sequence of 32 bits in a row 

|     |     |     | 
|:---:|:---:|:---:|
| MSB | &hellip; | LSB |
|  0  |          |  0  |


#### Figure B: Mapping from 32-bit row pattern into leftmost run start with length

|     |     |     |     |
|:---:|:---:|:---:|:---:|
|Pattern|&rarr;| Start | Length |
| 00000000 | | 0 | 32 |
| 00000001 | | 0 | 31 |
| &vellip; | |  |    |
| 80000000 | | 1 | 31   |
| 80000001 | | 1 | 30   |
| &vellip; | |  |    |
| FFFFFFFE | | 30 |  1   |
| FFFFFFFF | | 31 |  0   |


