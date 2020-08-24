# Merge lines between regions

We can now merge lines between points.  Before merging, the lines come close together.  The following screen shot shows the discontinuity.  The Yellow 'x' indicate the endpoints for the left region.  The green 'x' indicate the endpoints of the right region.  The red lines are the region separators.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/90992624-ff4b8200-e57e-11ea-97de-9ab47da024d7.png">

With merging, we can connect two lines across the two regions.  The screen shot below shows one pair of lines connected.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/90992783-e42d4200-e57f-11ea-84c3-16e7426d5097.png">


# Increase blur of region mask each iteration

In certain cases, a trifinder cannot be generated for certain regions.

On solution is to increase the blur factor used on the raster mask.

**This seems to work.**

