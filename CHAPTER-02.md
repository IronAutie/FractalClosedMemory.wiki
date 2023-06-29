[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/DISCUSSION)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-01)

[ >](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-03)

### Discussion:  Chapter 2, Searching.

[Plate 1 of Chapter 2](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-001-OF-026:-FRACTAL-MARK-AND-SWEEP-MACHINE-POINTER) 
shows how an application views a pointer to its own given memory space, assuming the most significant bit (MSB) of the pointer is drawn on the left-hanbd-side of the illustration.

The memory space is divided into two equal parts. If the MSB has a value of zero, then the pointer is to be seen as natural for the microprocessor's architecture. Otherwise (the MSB having a value of one) this is a _wrapped pointer_ [], so called because this pointer must be "unwrapped" into a natural pointer before its data can be evaluated or modified.  

Wrapped pointers are a common part of virtual computer architectures, designed for portabilty, so that the same programming language may be executed on a variety of real computers, a concept known as portability [], for allocating memory for program variables [].

This particular wrapped pointer design represents an uninterrupted sequence of allocated sectors of memory: a 15-bit field for the starting sector of the allocation (to be called the _sector field_), with another 15-bit field respresenting the length of the allocation in sectors (to be called the _length field_).

The 15-bit sector field addresses sectors starting from 0 to 32767.  The 15-bit length field describes sector lengths starting from 1 to 32768. Hence this wrapped pointer design can comfortably span all memory covered by the entire fractal as described.  (If more sectors are needed, additional depth of the fractal would become necessary, along with a wide microprocessor architecture, a topic reserved for a future discussion).

[Plate 2](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-002-OF-026:-FRACTAL-MARK-AND-SWEEP-EXAMPLE-NEW-POINTER)
is an overview of how the sector field is used.  The relation is given mapping the sector index number-line one-to-one and onto the memory address number-line, such that: the memory address is the start of memory plus the sector number scaled by the sector's size in bytes.

It can now be demonstrated how a new wrapped pointer is created.  

[Plate 3](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-003-OF-026:-FRACTAL-MARK-AND-SWEEP-ADDRESS-CREATION) begins with an unused fractal data structure.  Only the initial plane with its initial row is shown for clarity.

[Plate 4](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-004-OF-026:-FRACTAL-MARK-AND-SWEEP-ADDRESS-DECODING)
shows that once the start sector and allocation length in sectors is known, these are filled in a register, with the MSB of the register raised to indicate the register's contents are a wrapped pointer.

(It will be up to the application to detect this raised bit and thus pass the identified wrapped pointer to a library to get the memory allocation's actual address in RAM, an implementation of the above relation).

[Plate 5](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-005-OF-026:-FRACTAL-MARK-AND-SWEEP-CREATING-A-NEW-POINTER)
shows how the wrapped pointer could be created in psuedo-code.  [Plate 6](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-006-OF-026:-FRACTAL-MARK-AND-SWEEP-TRANSLATE-NEW-POINTER-TO-REAL-ADDRESS) shows psuedo-code for translating a wrapped pointer into a RAM address.

[Plate 7](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-007-OF-026:-FRACTAL-MARK-AND-SWEEP-EXAMPLE-SINGLE-LINE-ALLOCATION) shows an example of the state of affairs that started from [Plate 3](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-003-OF-026:-FRACTAL-MARK-AND-SWEEP-ADDRESS-CREATION), after an allocation 32 sectors in length starting from sector 0 was returned by routines contained in Fractal Mark And Sweep.  Note how sector 0 forms an indirect reference.  All bits in the first row of the first plane of the fractal data structure are marked.  Counts for the initial row, initial plane, and the entire cube independently denote 32 bits of allocation for their respective level of fractal.  (Note:  the sector and length fields of the resulting wrapped pointer will be set to 0 and 32 respectively, not shown in this example for clarity).

[Plate 8](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-008-OF-026:-FRACTAL-MARK-AND-SWEEP-EXAMPLE-ADJACENT-LINES-ALLOCATION) shows a more involved example of using sector counting, starting again from an empty fractal (top half of drawing) but then allocating 64 sectors in length starting from sector 0.  Note how two row counters are set to 32 sectors each, with the plane-level count set to 64 sectors total.

[Plate 9](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-009-OF-026:-FRACTAL-MARK-AND-SWEEP-EXAMPLE-PARTIAL-LINES-ALLOCATION) shows more involved examples demonstrating the flexibility of Fractal Mark And Sweep in compensating for fragmentation [] of small granularities. 

The top half of this drawing shows how it skips a gap (sequence of available memory) which is insufficient for the desired allocation, within plane 0.  Row 0 of plane 0 has a count of 24 sectors in use (out of 32 total for the row), leaving a row with unsufficient sectors available for a 12-sector allocation.  The algorithm bypasses row 0 in favor of row 1, returning a starting sector of 32 with an allocation length of 12 sectors.  The sector count on row 1 is updated accordingly. 

The bottom half of this drawing shows how it will react differently given the same initial plane and rows counts, when the requested allocation length is different.  The algorithm recognizes a cross-line situation and decides to use it.  Here, the starting sector will be 24 with a sector length of 24, because the final 8 sectors of row 0 are recognized as unused, _immediately followed by_ a gap of 16 sectors.

[Plate 10](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-010-OF-026:-FRACTAL-MARK-AND-SWEEP-EXAMPLE-INSIDE-LINE-ALLOCATION) shows examples where greater precision in searching for unused sectors is required.  Assume these three rows are examples of plane 0, row 0, with identical row counts, but with gaps of 8 sectors existing but in different places:  left-hand, center, and right-hand sides.  The sector usage count at 24 are the same for these rows, but how can the different gaps in the row-detail of the fractal be found?

[Plate 11](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-2-DIAGRAM-011:-FRACTAL-MARK-AND-SWEEP-INSIDE-ROW-LOOK-UP-TABLE-EXAMPLE) shows an example framework of a mapping for scanning any 32 bit pattern (as shown in Figure A) to find a starting bit position ( 0 to 31 - or 5 bits) with length (0 to 32) of already clear bits in the pattern: a variation of determining the Hamming Weight [] of the inverse of the pattern.  

The next three plates show tables representing the main calculations needed to scan 32 bit patterns to grant memory allocation requests:

[Plate 12](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-2-DIAGRAM-012:-FRACTAL-MARK-AND-SWEEP-INSIDE-ROW-LEFT-HAND-SEARCH-LUT) is a mapping to find the widest ending (left-hand) pattern for the final potential row able to _complete_ satisfying the request.

[Plate 13](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-013-OF-026:-FRACTAL-MARK-AND-SWEEP-INSIDE-LINE-RH-SEARCH-LUT) is a mapping to find the widest starting (right-hand) result for the first potential row able to _begin_ satisfying the request.

[Plate 14](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-014-OF-026:-FRACTAL-MARK-AND-SWEEP-INSIDE-LINE-CTR-SEARCH-LUT) is the in-row center search algorithm: a tuple-to-tuple mapping to find the subpattern starting with most significant bit possible enclosed for the first potential row able to by itself satisfy a sector allocation request. It takes the intersection of row pattern index, found with a request with up to 32 sectors for the row pattern to grant, returning the tuple of starting bit position with length that is the closest fit, if any.  

[Plate 14](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-DIAGRAM-014-OF-026:-FRACTAL-MARK-AND-SWEEP-INSIDE-LINE-CTR-SEARCH-LUT) is also the table providing the solutions to the dilemma posed in [Plate 10](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-02-PLATE-010-OF-026:-FRACTAL-MARK-AND-SWEEP-EXAMPLE-INSIDE-LINE-ALLOCATION) for determining the same ammount of sectors posed in different starting locations in the same row.

(NOTE: For each type of calculation (left-hand, center, and right-hand) a brute-force approach would involve a pre-computed table of (2 ** 32) * 32 possible solutions, very expensive in programmable read-only-memory but possibly worth it in some applications.  Appendix A of the discussion shows example algorithms suitable for smaller systems, such as were used during initial development.


 

