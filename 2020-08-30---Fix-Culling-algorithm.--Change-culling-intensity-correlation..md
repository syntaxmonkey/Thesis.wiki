# Fix culling algorithm.

We use the exterior vertices as the seed for drawing the contour lines.  However, the order of the exterior points is circular.  Sorting the lines based on external vertex was not enough.  In many cases, there are lines in the region that are closer than they should be.

