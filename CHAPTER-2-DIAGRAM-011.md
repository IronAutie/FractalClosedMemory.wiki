#### Figure A:  Maximum sequence of 32 bits in a row 

|     |     |     | 
|:---:|:---:|:---:|
| MSB | &hellip; | LSB |
|  0  |          |  0  |


#### Figure B: Mapping from 32-bit row pattern into run start with length

|     |     |     |     |
|:---:|:---:|:---:|:---:|
|Pattern|&rarr;| Run | Length |
| 00000000 | | 0 | 32 |
| 00000001 | | 0 | 31 |
|  &vellip;        | |  |    |
| 80000000 | |  |    |
| 80000001 | |  |    |
|  &vellip;        | |  |    |
| FFFFFFFE | |  |    |
| FFFFFFFE | |  |    |


