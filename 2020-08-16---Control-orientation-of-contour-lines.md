# Adding orientation to the regions

Currently, the orientation of the contour lines are random. Options:
1. Set orientation based on the intensity.
2. Set orientation based on x, y coordinates of the region.
3. Set orientation based on the triangle distribution in the flattened mesh.


# SLIC0

Could we utilize this mode to produce better segmentation?  https://www.epfl.ch/labs/ivrl/research/slic-superpixels/#SLICO

## Results of SLIC0

SLIC0 tends to make the regions more normal in shape.  The first image is without SLIC0 while the second impact is with SLIC0.  We tend to lose some shape information.

<figure>
<img width="577" alt="image" src="https://user-images.githubusercontent.com/18120151/90708552-13823d00-e268-11ea-8f01-f86cfb73127d.png">
<figcaption>Without SLIC0</figcaption>
</figure>


<figure>
<img width="568" alt="image" src="https://user-images.githubusercontent.com/18120151/90708505-fa798c00-e267-11ea-96d2-c27285598eef.png">
<figcaption>With SLIC0</figcaption>
</figure>


# Line continuity between regions

We are going to try to add line continuity between regions.  
TODO:
1. Create distance metric for each region.
2. Find the pixels that are within 2 pixels of the edge.  We will utilize chessboard metric instead of taxicab metric.  https://stackoverflow.com/questions/40492159/find-distance-from-the-edge-of-a-numpy-array.
3. Find the 


## Distance raster

We can now generate a distance raster based on the region raster.  The distance raster will now be used to determine which points are close enough to an edge for potential merging with other regions.  We will also use the distance raster as the basis for region adjacency graph.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/18120151/90712791-c905be00-e271-11ea-94be-139985c94e94.png">

<img width="465" alt="image" src="https://user-images.githubusercontent.com/18120151/90712800-cefb9f00-e271-11ea-81ff-25e5a879fd2a.png">

TODO:
1. Based on the Distance raster, we need to detect which lines are in the edge.
2. We can check the distance between points from each region.  However, we would need to constant perform transformations.  Is there an alternative?

We also crop the contour lines based on the region raster.

When we draw the contour lines, we adjust for relative location.

We can calculate the topLeftTarget and bottomRightTarget with 

`regionCoordinates = regionMap.get( index  )`

`topLeftTarget, bottomRightTarget = SLIC.calculateTopLeft( regionCoordinates )`

# Finding points on the region edge pixels

Can now find and plot the points that exist on the edge pixels.

For diagnostic purposes, we mark the edge points with a green 'x'.  Here is a rendered region with the highlighted edge points.

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/18120151/90970082-357cf900-e4ce-11ea-8e4c-e155099264c5.png">

This is a close of the region providing a better view of the edge points.

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/18120151/90970093-47f73280-e4ce-11ea-913d-5a37591d0c75.png">



