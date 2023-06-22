### Chapter 6

A review of the literature seems to reveal more algorithms supporting bin-packing for two
or more dimensions, than for just one.  

For one-dimension bin-packing there are a diverse bestiary of bin-packing search heuristics, 
literally even some mimicking the actions of beasts such as bees[] or whales[], others using 
genetics[], or harmonic series progressions[].  I haven't found anything yet regarding a search
heuristic employing computational geometry other than the original tried and true ones devised
during the beginnings of computer science[], none of which appear to employ a fractal.

However, for two or more dimensions, the field of bin-packing is a currently vigorous and
well-studied field with plenty of competition.  An in-depth exploration is not strictly 
necessary as we are not trying to develop higher dimension searching here, but I noticed a 
few interesting items about this which may have implications to one dimensional searching.

An easy example of two dimensional bin-packing is Fortune's algorithm[]. It creates what is
known as a Voronoi diagram [], which a set of two-dimensional shapes known as Voronoi tessellations []
which are most efficiently cut out of a plane of available area. Each tessellation has a central
position surrounded by a set of sides.

