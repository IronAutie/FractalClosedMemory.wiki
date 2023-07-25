[^^](https://github.com/IronAutie/FractalClosedMemory/wiki/DRAWINGS)

[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DRAWINGS)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-2-DIAGRAM-001-OF-026:-FRACTAL-MARK-AND-SWEEP-MACHINE-POINTER)

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-003-OF-026:-FRACTAL-MARK-AND-SWEEP-ADDRESS-CREATION)


```topojson
{
  "type": "Topology",
  "transform": {
    "scale": [0.0005000500050005, 0.00010001000100010001],
    "translate": [210, 0]
  },
  "objects": {
    "example": {
      "type": "GeometryCollection",
      "geometries": [
        {
          "type": "Point",
          "properties": {"prop0": "value0"},
          "coordinates": [4000, 5000]
        },
        {
          "type": "LineString",
          "properties": {"prop0": "value0", "prop1": 0},
          "arcs": [0]
        },
        {
          "type": "Polygon",
          "properties": {"prop0": "value0",
            "prop1": {"this": "that"}
          },
          "arcs": [[1]]
        }
      ]
    }
  },
  "arcs": [[[4000, 0], [1999, 9999], [2000, -9999], [2000, 9999]],[[0, 0], [0, 9999], [2000, 0], [0, -9999], [-2000, 0]]]
}
```

Table of Planes in Cube (Entire Allocation Map)
| Index | Bit Count |
|:-----:|:---------:|
|   0   | 1 |
| &vellip; | |
|  31   | 0 |

Table of Rows in Plane 0
| Index | Bit Map  | Bit Count |
|:-----:|:--------:|:---------:|
|   0   | 80000000 | 1 |
| &vellip; | |
|  31   | 00000000 | 0 |




