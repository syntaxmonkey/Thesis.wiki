# Merge lines between regions

We can now merge lines between points.  Before merging, the lines come close together.  The following screen shot shows the discontinuity.  The Yellow 'x' indicate the endpoints for the left region.  The green 'x' indicate the endpoints of the right region.  The red lines are the region separators.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/90992624-ff4b8200-e57e-11ea-97de-9ab47da024d7.png">

With merging, we can connect two lines across the two regions.  The screen shot below shows one pair of lines connected.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/90992783-e42d4200-e57f-11ea-84c3-16e7426d5097.png">


## Increase blur of region mask each iteration

In certain cases, a trifinder cannot be generated for certain regions.

On solution is to increase the blur factor used on the raster mask.

**This seems to work.**

## Improving line merging

When the lines in different regions have different angles, merging the lines does not produce a v-shaped line that doesn't look like a single continuous line.

One option for improve the appearance of the line is to remove the end points from both lines.  The second point from the end then becomes the new end points.  The middle location between the two points becomes the new intersection between the two lines.
This approach requires the two lines to have at least 3 points.


# Control angle of lines

We can now control the general angle of the lines in the original mesh regions.  Because there are contours in the regions, the contour lines are not going to follow the intended angle directly.  Here are a few images 

0 degrees

<img width="830" alt="image" src="https://user-images.githubusercontent.com/18120151/91253679-63607880-e72e-11ea-99e5-86e2e1799518.png">
<img width="819" alt="image" src="https://user-images.githubusercontent.com/18120151/91253685-69565980-e72e-11ea-915f-fe8a5dcb71e2.png">


45 degrees

<img width="843" alt="image" src="https://user-images.githubusercontent.com/18120151/91253558-18defc00-e72e-11ea-9a59-793537f15229.png">
<img width="838" alt="image" src="https://user-images.githubusercontent.com/18120151/91253585-2a280880-e72e-11ea-829d-2f695a64089f.png">


## Implement angle based on region intensity

<img width="828" alt="image" src="https://user-images.githubusercontent.com/18120151/91254774-39f51c00-e731-11ea-8809-0fe13c243fab.png">
<img width="813" alt="image" src="https://user-images.githubusercontent.com/18120151/91254806-4bd6bf00-e731-11ea-9620-163451da322a.png">

