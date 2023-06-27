[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/DISCUSSION)

<code>&nbsp;</code>

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02)

### Discussion:  Chapter 1, Overview.

[Plate 1](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-01-PLATE-001-OF-001:-FRACTAL-MARK-AND-SWEEP-DATA-STRUCTURE) shows the overview of the data structure forming Fractal 
Mark And Sweep:  a linear bitmap representing
memory usage, taken from the basic definition of mark-and-sweep
algorithms [], on which is overlaid four recursive levels of a
thirty-two branch tree.  

This is taken from the octree concept used for fast traversal of problem
search spaces in a variety of practical applications[], but the branch 
width is expanded to the natural index register size[] of a 32-bit wide
microprocessor architecture[].

The levels, from root to leaves are termed as _cube_, _plane_, _row_, and _sector_.
There is the one cube having 32 planes, each plane has 32 rows, each row
row in turn as 32 sectors.  Hence, the number of sectors over which a search
for free memory can be conducted at its simplest, is 1 * 32 * 32 * 32 = 32768.
An isomorphic relation based on simple arithmetic maps sectors in the tree onto contiguous RAM.

Every node in the tree at every level has its own count of sectors used, maintained
to help steer a new search for the next region of unused memory that a program needs [].

A sector counts itself, being a bit of just values 0 or 1.  A row counts a sector usage
from 0 to 32 sectors, reflecting the space that a row takes as a 32-bit microprocessor
register either in-chip or in RAM.  A plane counts the combined sectors usage of the 32
rows it controls, in other words 32 * 32 = 1024.  At the top level, a cube counts the combined
sector usage of the planes it controls, in other words 32 * 32 * 32 = 32768.

The tree-based data structure, being a recursive data structure with counts at all levels,
satisfies the description of a fractal shape[], which is why the allocator is named so.





