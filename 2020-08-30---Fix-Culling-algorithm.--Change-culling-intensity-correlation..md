# Fix culling algorithm.

We use the exterior vertices as the seed for drawing the contour lines.  However, the order of the exterior points is circular.  Sorting the lines based on external vertex was not enough.  In many cases, there are lines in the region that are closer than they should be.

<img width="844" alt="image" src="https://user-images.githubusercontent.com/18120151/91673084-3a5e3000-eb00-11ea-9776-17385d32539b.png">

We fix this by sorting the external vertices in a sequential order traversing the circumference of the flattened mesh.  When culling the lines, we also check that lines are far enough away from the current line AND far enough from any existing line accepted in the region.  The result is that regions with higher intensity regions do not have lines that are too close together.

<img width="868" alt="image" src="https://user-images.githubusercontent.com/18120151/91673190-e56ee980-eb00-11ea-8587-d4a114767a46.png">


# Change line density correlation algorithm

The line density was inversely correlated with the region intensity.  Regions with high intensity, toward 255, will have lower line density while regions with lower intensity, will have high line density.  Unfortunately, the linear transformation does not sufficiently reduce the line density in high intensity regions.

