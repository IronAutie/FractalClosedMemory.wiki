[^^](https://github.com/IronAutie/FractalClosedMemory/wiki/DRAWINGS)

[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DRAWINGS)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-2-DIAGRAM-001-OF-026:-FRACTAL-MARK-AND-SWEEP-MACHINE-POINTER)

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-003-OF-026:-FRACTAL-MARK-AND-SWEEP-ADDRESS-CREATION)

``` topojson
{
  "type":"Topology",
  "transform":{
    "scale": [1,1],
    "translate": [0,0]
  },
  "objects":{ 
    "two-squares":{
      "type": "GeometryCollection",
      "geometries":[
        {"type": "Polygon", "arcs":[[0,1]],"properties": {"name": "Left_Polygon" }},
        {"type": "Polygon", "arcs":[[2,-1]],"properties": {"name": "Right_Polygon" }}
      ]
    },
    "one-line": {
      "type":"GeometryCollection",
      "geometries":[
        {"type": "LineString", "arcs": [3],"properties":{"name":"Under_LineString"}}
      ]
    },
    "two-places":{
      "type":"GeometryCollection",
      "geometries":[
        {"type":"Point","coordinates":[0,0],"properties":{"name":"Origine_Point"}},
        {"type":"Point","coordinates":[0,-1],"properties":{"name":"Under_Point"}}
      ]
    }
  },
  "arcs": [
    [[1,2],[0,-2]],
    [[1,0],[-1,0],[0,2],[1,0]],
    [[1,2],[1,0],[0,-2],[-1,0]],
    [[0,-1],[2,0]]
  ]
}
```


```geojson
{
  "type": "Polygon",
  "coordinates": [
      [
          [ 300,     300 ],
          [ 300.032, 300 ],
          [ 300.032, 300.032 ],
          [ 300,     300.032 ],
          [ 300,     300 ]
      ]
  ]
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




