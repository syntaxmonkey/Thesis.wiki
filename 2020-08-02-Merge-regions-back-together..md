# Need to merge the regions to resemble the original image.

## Determining relative X, Y of each region

We know the region index before we call processMask.  

From the region information, we can we determine the delta X, delta Y?

We have the regionMap variable hashmap?  Yes.  We can obtain the coordinates in the region.  Then, we can find the top-left coordinate.

`regionCoordinates = regionMap.get(region)`

### Let's test this.  When drawing the raster, we can mark the topLeft pixel.

As it turns out, the "topLeft" are actually the intersection of the top pixel and the left most pixel.  It is NOT the topLeft active pixel.





