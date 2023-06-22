[ ^](https://github.com/IronAutie/FractalClosedMemory/wiki/DISCUSSION)

[ <](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-06)

<code>&nbsp;</code>

### Chapter  7

[The discussion in Chapter 5](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-05) shows an avenue for further work to increase the speed and/or
efficiency of Fractal Mark And Sweep, by experimenting with the order and criterion of the fractal
tree search from breadth-first-search to something else.

The discussion of Chapter 6 [The discussion in Chapter 6](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-06) shows a different avenue for further work, by devising an algorithm
combining the results of Fractal Mark And Sweep's one-dimensional Voronoi diagram output, one result
per dimension to be combined, into a Voronoi diagram of higher dimension.

[The implications in Chapter 6](https://github.com/IronAutie/FractalClosedMemory/wiki/CHAPTER-06) gives rise to a question needing answered:  why bother competing
in the work of researching a better one-dimensional memory fit algorithm when one can utilize 
the results of a well-known and efficient bin-packer of two dimensions or higher, project the 
results to a one-dimensional number line, then use that as the memory allocation oracle[] for 
the operating system?