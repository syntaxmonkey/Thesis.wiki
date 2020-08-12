# Goals for this week

This week, we focus on applying the tool to basic shapes.  At the moment, segmenting and contouring portraits still doesn't provide the viewer with enough information for the user to discern the original image.  We work on refining the algorithm to display details of the original image.  

We will also experiment with the following parameters:
1. Number of segments.  This can be set based on the size of the image.  Try to determine at what point the number of regions produces enough details.
2. Try controlling the angle of the lines based on the distribution of triangles in the flattened mesh.
3. Control the density of lines in a region based on the greyscale intensity of the region.
4. Try some other basic images
4.1. Basic square
4.2. Basic letter
4.3. More complex simple shapes

## Controlling line density based on the region intensity

We currently calculate the greyscale intensity for regions in range [0...1].  Darker regions are toward 0 while lighter regions are toward 1.

We can now control the line density base on the intensity of the region, however, it is still not perfect.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89973174-b239e880-dc2d-11ea-86ea-9d580a18409e.png">




## Set the intended region count dynamically

Currently we don't have a logical approach to the number of regions.  One approach is to target the number of pixels in each region.  Some values to try:
1. 800
2. 700
3. 600
4. 500
5. 400
6. 300

Implemented this feature.  We now set the region target pixel count.  The tool dynamically calculates the number of regions.
