#### Figure A: Framework of a table to map a row pattern index with allocation request, into a bit sequence with length. 

|     |     |     |     |     |     |     |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Pattern|X|Request|&rarr;|Start|,|Length|
| 00000000 | |  1 | | |
|          | | &vellip; | | |
|          | | 32 | | |
| &vellip; | | | | |
| FFFFFFFF | |  1 | | |
|          | | &vellip; | | |
|          | | 32 | | |


#### Figure C: Mapping from 32-bit row pattern into right-hand run start with length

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


#### Figure D: Mapping from 32-bit row pattern into left-hand run start with length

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


