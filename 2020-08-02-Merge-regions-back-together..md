# Need to merge the regions to resemble the original image.

## Determining relative X, Y of each region

We know the region index before we call processMask.  

From the region information, we can we determine the delta X, delta Y?

We have the regionMap variable hashmap?  Yes.  We can obtain the coordinates in the region.  Then, we can find the top-left coordinate.

`regionCoordinates = regionMap.get(region)`

### Let's test this.  When drawing the raster, we can mark the topLeft pixel.

As it turns out, the "topLeft" are actually the largest values in the raster.  From a display perspective, this is actually the bottomRight pixel.  Notice the non-yellow pixel in the bottom right hand corner.

<img width="768" alt="image" src="https://user-images.githubusercontent.com/18120151/89126719-fbfc3380-d4b5-11ea-9ed2-f628ba969227.png">

