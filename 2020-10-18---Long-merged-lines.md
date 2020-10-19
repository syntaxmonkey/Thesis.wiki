In the current implementation, the lines span a single region.  We make attempts to "merge" lines between regions.  However, the seams between the regions, the connection points between the lines are still very much visible.  

We will attempt to merge the lines such that they are continuous across multiple regions.  Also, instead of simply connecting the lines between different regions, we will attempt to redraw the lines through each region.

# Reduce the number of regions

Before attempting to create multi-region continuous lines, we will attempt to etch the images with reduced number of regions: 50 and 100.

## Result 

Although the regions are larger and hence the lines are longer, the resulting images lose some features in the image.

![image](https://user-images.githubusercontent.com/18120151/96389622-83d11000-117e-11eb-8d51-a3511f37ccde.png)
