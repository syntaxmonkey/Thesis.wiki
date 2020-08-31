# Fix culling algorithm.

We use the exterior vertices as the seed for drawing the contour lines.  However, the order of the exterior points is circular.  Sorting the lines based on external vertex was not enough.  In many cases, there are lines in the region that are closer than they should be.

<img width="844" alt="image" src="https://user-images.githubusercontent.com/18120151/91673084-3a5e3000-eb00-11ea-9776-17385d32539b.png">

We fix this by sorting the external vertices in a sequential order traversing the circumference of the flattened mesh.  When culling the lines, we also check that lines are far enough away from the current line AND far enough from any existing line accepted in the region.  The result is that regions with higher intensity regions do not have lines that are too close together.

<img width="868" alt="image" src="https://user-images.githubusercontent.com/18120151/91673190-e56ee980-eb00-11ea-8587-d4a114767a46.png">


# Change line density correlation algorithm

The line density was inversely correlated with the region intensity.  Regions with high intensity, toward 255, will have lower line density while regions with lower intensity, will have high line density.  Unfortunately, the linear transformation does not sufficiently reduce the line density in high intensity regions.

<img width="867" alt="image" src="https://user-images.githubusercontent.com/18120151/91673379-d9375c00-eb01-11ea-85bf-7ad7b8ad076e.png">

We can utilize other transformations.  In the image below, we implement an exponential transformation for line distance based on region intensity.  As a result, regions with high intensity have significantly lower line density.

<img width="882" alt="image" src="https://user-images.githubusercontent.com/18120151/91673387-e2c0c400-eb01-11ea-9e08-6aebbc1b01ba.png">



## Allow blank regions

Currently, regardless of the intensity of the region, we always draw the first line.  As a result, even a region with maximum intensity will have a line.

To counteract this behaviour, we have added an intensity threshold check.  If the region threshold is above value K, we will skip drawing lines in that region.  The first image used the old algorithm while the second image allows blank regions.  This is another behaviour we can control.  I'm not entirely sure we want the blank region to always be true.

![image](https://user-images.githubusercontent.com/18120151/91747040-8904dc00-eb8b-11ea-92fd-2fb193fa9ea1.png)

![image](https://user-images.githubusercontent.com/18120151/91747058-8efabd00-eb8b-11ea-9f83-ff5a5c0916ff.png)

