[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/DISCUSSION)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-04)

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-06)

### Chapter  5

To begin discussing the implications of Fractal Mark And Sweep as a memory allocator, we first 
mention for comparison the naive online First Fit approximation algorithm for bin-packing <sup>[ ]</sup> in a 
closed interval of random-access-memory RAM registers used by a microprocessor <sup>[ ]</sup>.

First Fit works by sweeping the random access memory, from low to high index, for an unused series of adjacent registers
whose gap is sufficiently large to satisfy the caller's request for memory.  This gap is 
know as the "bin" when describing such algorithms.  

In actual practice, if memory reuse <sup>[ ]</sup> is not a requirement, pointer to the 
unused end of the remaining memory space is maintained for best speed.  Otherwise, we can keep 
track of the unused memory remaining through a variety of means, an example being a memory sector utilization 
map where each bit represents a sector in use<sup>[ ]</sup>.

Fractal Mark And Sweep works as a "drop-in" replacement for First Fit.

The central premise of Fractal Mark And Sweep is an isomorphism between a wrapped pointer notational
space and the RAM index number space.

The isomorphism is in the form of a 4-level 32-way tree serving as the intermediate data structure,
a generalization of recursive octree data structures for supporting rapid searches by dividing the
search space into areas marked as the nodes of the octree <sup>[ ]</sup>.  As such, this is a form
of fractal <sup>[ ]</sup>, hence the term as part of the description.

Our isomorphism is expressed as a short body of arithmetic identities.

The lowest levels of the tree are individual bits in their own sector utilization map.  The middle and 
upper levels of the tree maintain additive counts of all sectors so far utilized under their control.
The combined sector occupancy map, alongside all the intermediate sector counts, steer the search.

Using a tree this way allows the possibility of all kinds of "firsts" to be considered rather than
First Fit's consideration of only the "first" location in linear RAM with the necessary gap <sup>[ ]</sup>.  

As currently implemented, Fractal Mark And Sweep utilizes a breadth-first-search <sup>[ ]</sup> 
through the tree to find the first potential gap, or bin, to assign to the next memory object needed 
by the application.

We can adjust the speed or quality of the search by changing the tree search heuristic.  We do this
already somewhat by traversing chunks of the tree whose size is proportional to the request.