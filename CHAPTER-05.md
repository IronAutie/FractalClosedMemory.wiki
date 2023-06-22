### Chapter  5

To begin discussing the implications of Fractal Mark And Sweep as a memory manager, we first 
mention for reference the naive online First Fit approximation algorithm for bin-packing <sup>[ ]</sup> in a 
closed interval of random-access-memory RAM registers used by a microprocessor <sup>[ ]</sup>.

First Fit works by sweeping the random access memory for an unused series of adjacent registers
whose gap is sufficiently large to satisfy the caller's request for memory.  In actual practice,
of garbage collection <sup>[ ]</sup> is not a requirement, pointer to the unused end of the 
remaining memory space is maintained for best speed.  Otherwise, we can keep track of the unused
memory remaining through a variety of means, a simple example being a bit-map <sup>[ ]</sup>.

Fractal Mark And Sweep is intended to be a "drop-in" replacement for the naive online First Fit
approximation algorithm for bin-packing in a closed interval of random access memory 

The central portion of this algorithm utilizes an isomorphism between a wrapped pointer notational
space and the random access memory space.

The isomorphism is in the form of a 4-level 32-way tree serving as the intermediate data structure,
expressed as a series of arithmetic identities.  