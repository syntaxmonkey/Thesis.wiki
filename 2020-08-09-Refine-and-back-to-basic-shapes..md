# Goals for this week

This week, we focus on applying the tool to basic shapes.  At the moment, segmenting and contouring portraits still doesn't provide the viewer with enough information for the user to discern the original image.  We work on refining the algorithm to display details of the original image.  

We will also experiment with the following parameters:
1. Number of segments.  This can be set based on the size of the image.  Try to determine at what point the number of regions produces enough details.
2. Try controlling the angle of the lines based on the distribution of triangles in the flattened mesh.
3. Control the density of lines in a region based on the greyscale intensity of the region.

