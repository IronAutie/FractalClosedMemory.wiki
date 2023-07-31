[^^](https://github.com/IronAutie/FractalClosedMemory/wiki/DRAWINGS)

[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DRAWINGS)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-020-OF-026:-FRACTAL-MARK-AND-SWEEP-MEDIUM-ALLOCATION-CASE)

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-022-OF-026:-FRACTAL-MARK-AND-SWEEP-BETWEEN-PLANES-SEARCH)

```
case x ≤ (2 * SECTORS_PER_PLANE)  // x is number of sectors requested
    for each (p ∊ C.all_but_final_plane)
       s ← multiple_rows_test (p, p.next_plane, x)
       if s return s 
       continue

    return ∅


x ≤ (2 * SECTORS_PER_PLANE)       // default
    return Fractal Mark & Sweep Between Planes (x)
```

|                |   |                         |   |                     |
|:--------------:|:-:|:------------------------|:-:|:--------------------|
| Chapter 2      |   | <u>Fractal Mark & Sweep</u> |    | (c) Andrew Jonathan | 
| Plate 21 of 26 |   |LARGE AND HUGE ALLOCATION|   | Fine CC SA-BY-3.0   |
|                |   |                         |   |                     |