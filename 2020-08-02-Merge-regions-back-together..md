# Need to merge the regions to resemble the original image.

## Determining relative X, Y of each region

We know the region index before we call processMask.  

From the region information, we can we determine the delta X, delta Y?

We have the regionMap variable hashmap?  Yes.  We can obtain the coordinates in the region.  Then, we can find the top-left coordinate.

`regionCoordinates = regionMap.get(region)`

### Let's test this.  When drawing the raster, we can mark the topLeft pixel.

As it turns out, the "topLeft" is actually the intersection of the top pixel and the left most pixel.  It is NOT the topLeft active pixel.

`topLeft = (np.max(regionCoordinates), np.max(regionCoordinates))`

<img width="820" alt="image" src="https://user-images.githubusercontent.com/18120151/89127013-441c5580-d4b8-11ea-8021-ffc613a896de.png">

When generating the coordinates for the mask, we further pad the x,y coordinates by 5.  When we account for this padding, we finally find the actual top left corner.

`shiftx, shifty = topLeft[0]-5, topLeft[1]-5`

<img width="834" alt="image" src="https://user-images.githubusercontent.com/18120151/89127324-c1e16080-d4ba-11ea-95c7-6bf84d2fecbe.png">

So, to place the contour lines back onto the original image, we need to perform the following transformation:

`x, y = x + shiftx + 5, y + shifty + 5`

## Recreating canvas of original image.

Should be the same size as the original image.

We have the region merging working.  Here is a screenshot of the original image regions along with the merged imaged of the first 10 regions.

<img width="820" alt="image" src="https://user-images.githubusercontent.com/18120151/89143368-57f7a400-d518-11ea-9565-de1f09f02685.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89143381-63e36600-d518-11ea-801b-8ed27fa77b9d.png">

There are still some outstanding issues:
1. Since we utilized the opening operation on the original mask, the contour lines will be larger than the original region size.  The contour lines take up more space than the original regions and somewhat overlap.
2. The density of the lines is quite high.  We need to perform some level of line culling.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89144870-f6860400-d51c-11ea-863f-0801147914b1.png">

## Fixing the overlap

1. Scale the generated contour lines by some fixed scale.
2. Draw the lines such that the line ends diminish.

If we change the scale to 85%, we produce the following:
<img width="1577" alt="image" src="https://user-images.githubusercontent.com/18120151/89145738-b70ce700-d51f-11ea-9906-3d1ffbebf783.png">


TODO:
1. Crop the contour lines before merging.  **done**
2. Try other images.
3. Overlay the contour lines on the SLIC regions.  **done**
4. Colour the SLIC regions based on average intensity of each region.  The intensity should be the greyscale intensity. **done**
5. Cull the contour lines based on line density.  Determine the distance between the contour lines based on an average distance between multiple points along each line. **done**

## Crop the contour lines

We'll obtain the pixels for each region.
We will perform the cropping based on the raster.
We will shift the coordinates of the contour lines to the coordinate system of the raster.  If the corresponding pixel in the raster is enabled, then we keep the line point.  Otherwise, we discard the line point.

Here are the results for region 11.  The first image are the generated contours.
<img width="400" alt="image" src="https://user-images.githubusercontent.com/18120151/89368810-683f8880-d6aa-11ea-804b-8d2e3cb9e8dc.png">

The cropped contour lines.
<img width="400" alt="image" src="https://user-images.githubusercontent.com/18120151/89368827-72618700-d6aa-11ea-9f95-2bc3528b19ab.png">

This raster was used for cropping.
<img width="400" alt="image" src="https://user-images.githubusercontent.com/18120151/89368867-945b0980-d6aa-11ea-9a0f-dda0fb7539bf.png">

The resulting merged regions after cropping.
<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89369074-1814f600-d6ab-11ea-903f-9c107a38b575.png">

## Convert the region raster to greyscale

The raster for the SLIC regions is already being processed.  It is false colour based on the the regionlabel.

`raster[i][j] = (regionLabel * 234867)%256`

We can convert the image to greyscale and calculate the average intensity for each region.  We can now display the average intensity of each region and display the boundaries of each region.

<img width="816" alt="image" src="https://user-images.githubusercontent.com/18120151/89489724-1f0a3a00-d779-11ea-9e97-39d256f5f901.png">

## Plot the contour lines onto the SLIC Regions

- Plot the regions onto the finished image.
- Plot the contour lines onto the finished image.
Can now draw contour lines onto SLIC regions for diagnostic purposes.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89698651-52bba000-d8f0-11ea-926a-d86af4c676d5.png">

Plotting all the regions back, we get the following:
<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89698938-ecd01800-d8f1-11ea-9c76-d41106e4dca0.png">

## Cull contour lines based on intensity of the region.

- Sort the exterior points when they are generated.

We can now cull the lines by only drawing every X lines.  Here is a sample where we only draw every third line.
<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89703628-611eb180-d91a-11ea-8007-7250245a3651.png">

- We can also cull based on the average distance between the lines.  We average out the distance between the respective end points and the center point.  If this average distance is greater than the radius * factor, then we draw the line.  Otherwise we skip it.  We continue to the next line and check the average distance against the last line drawn.

Here we use a factor of 3.
<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89704805-38e88000-d925-11ea-8b93-d88c06a23f18.png">

This uses a factor of 2.
<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89704818-5fa6b680-d925-11ea-82ca-292057bafa32.png">

### Finding the "Distance" between lines

We were using the average distance between the lines.  However, if we check the distance of the middle points of the lines, the resulting distances between the lines is more consistent.  Comparing the two images below, 3 point distance average vs middle point distance, the middle point distance check seems to produce more consistent line spacing most of the time.  In some cases, where the lines have significantly differing number of points or where the middle point in the lines are not aligned, the middle point distance check doesn't work as well.

However, for the 3 point distance average, curved lines that diverge at the ends are actually placed too close together.

3 point distance average between lines
<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89717222-454ef600-d982-11ea-8dfd-1fbaa6b6e1c3.png">

Middle point distance between lines
<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89717263-9e1e8e80-d982-11ea-8cf6-2905f1ea0ff1.png">

### Could we implement the closest pair of points algorithm?

The problem with using the middle point distance is that we cannot reliably determine the middle of the line based on the line point indeces.  Instead, we could potentially implement "Closest pair of points" algorithm to determine the minimum distance between the lines: https://en.wikipedia.org/wiki/Closest_pair_of_points_problem.

- May be able to use scipy.spatial package to calculate the distances: https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.cdist.html
- Can then find the points that are closest: https://thispointer.com/numpy-amin-find-minimum-value-in-numpy-array-and-its-index/

Implemented Closest Point pairs.  However, the spacing is unexpected.  Here is a screen shot of some lines when factor is 3.  The green dots indicate the starting line point while the red dot is the second line dot.  The distance between the green dot and the red dot is the shortest distance between the two lines.  In some cases where the points along one side of the line are closer together while the other end of the lines are further apart, we have a lot of culling and the lines are actually quite far apart.

<img width="532" alt="image" src="https://user-images.githubusercontent.com/18120151/89718936-4e938f00-d991-11ea-82f4-7e7337826e1d.png">

However, most of the regions that have relatively regular lines, the spacing is quite consistent.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89719072-8222e900-d992-11ea-9046-4750bb4d7fd9.png">


TODO:
1. Draw lines that are not perfectly vertical.
2. Draw cross hatching.

## Can now draw lines at an angle

Here are some images of different angles and their respective transformation.

15 degree angle

<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722733-23259a00-d9bb-11ea-9248-0a179aa0fca4.png">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722802-ee661280-d9bb-11ea-9613-c5cd72e02810.png">

40 degree angle

<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722744-39335a80-d9bb-11ea-86db-d0758b368bc7.png">

<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722798-df7f6000-d9bb-11ea-80d7-6a6e73d7c70b.png">

90 degree angle

<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722749-4d775780-d9bb-11ea-8839-1f0f7d8aa62f.png">

<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722780-b8c12980-d9bb-11ea-994a-f24cbe5802c4.png">

125 degree angle

<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722764-9202f300-d9bb-11ea-9038-dfe135987b6c.png">

<img width="500" alt="image" src="https://user-images.githubusercontent.com/18120151/89722770-a646f000-d9bb-11ea-90f1-c1db1a8703ad.png">


## Create cross hatch

We are able to draw the cross hatch on the flatted mesh.  However, we overwrite the line information each time we call drawLine.  Need to change the code so we merge the lines.

Cross hatching now works.

Example of cross hatch using 0 degrees and 90 degrees

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89723277-19ebfb80-d9c2-11ea-8375-403f84e88b23.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89723282-207a7300-d9c2-11ea-9849-a885ee610c10.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/89723291-3e47d800-d9c2-11ea-8e1a-12ff9ec7263e.png">

- Are there any other concerns?  For example, determining which lines to cull.
