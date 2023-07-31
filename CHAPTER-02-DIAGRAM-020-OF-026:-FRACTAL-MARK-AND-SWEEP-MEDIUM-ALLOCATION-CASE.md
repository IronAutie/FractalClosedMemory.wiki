[^^](https://github.com/IronAutie/FractalClosedMemory/wiki/DRAWINGS)

[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DRAWINGS)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-019-OF-026:-FRACTAL-MARK-AND-SWEEP-SMALL-ALLOCATION-HELPER-FUNCTIONS)

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-021-OF-026:-FRACTAL-MARK-AND-SWEEP-LARGE-AND-HUGE-ALLOCATION)

```
case x ≤ SECTORS_PER_PLANE  // x is number of sectors requested

    for each (p ∊ C.all_but_final_plane)
       s ← multiple_rows_test (p, x)
       if s return s 
       s ← multiple_rows_test (p, p.next_plane, x)
       if s return s
       continue

    s ← multiple_rows_test (C.final_plane, x)
    if s return s
    return ∅

```

|                |   |                         |   |                     |
|:--------------:|:-:|:------------------------|:-:|:--------------------|
| Chapter 2      |   | <u>Fractal Mark & Sweep</u> |    | (c) Andrew Jonathan | 
| Plate 20 of 26 |   | MEDIUM ALLOCATION CASE  |   | Fine CC SA-BY-3.0   |
|                |   |                         |   |                     |