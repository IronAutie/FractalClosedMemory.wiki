[^^](https://github.com/IronAutie/FractalClosedMemory/wiki/DRAWINGS)

[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DRAWINGS)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER‐02‐DIAGRAM‐018‐OF‐026:‐FRACTAL‐MARK‐AND‐SWEEP‐SMALL‐ALLOCATION‐CASE)

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-020-OF-026:-FRACTAL-MARK-AND-SWEEP-MEDIUM-ALLOCATION-CASE)


```
has_sectors (row, request)           // single row version 
    result ← CTR_LUT [row].magnitude) 
    if (result >= request) return result
    return ∅

has_sectors (row_a, row_b, request)  // pair of adjacent rows version 
    magnitude_a     ← RHT_LUT [row_a].magnitude
    magnitude_b     ← LFT_LUT [row_b].magnitude
    magnitude_total ← magnitude_a + magnitude_b
    if (request > magnitude_total) return ∅
    return RHT_LUT [row_a].edge

```

|                |   |                         |   |                     |
|:--------------:|:-:|:------------------------|:-:|:--------------------|
| Chapter 2      |   | <u>Fractal Mark & Sweep</u> |    | (c) Andrew Jonathan | 
| Plate 19 of 26 |   | SMALL ALLOCATION HELPERS|   | Fine CC SA-BY-3.0   |
|                |   |                         |   |                     |