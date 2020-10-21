In the current implementation, the lines span a single region.  We make attempts to "merge" lines between regions.  However, the seams between the regions, the connection points between the lines are still very much visible.  

We will attempt to merge the lines such that they are continuous across multiple regions.  Also, instead of simply connecting the lines between different regions, we will attempt to redraw the lines through each region.

# Reduce the number of regions

Before attempting to create multi-region continuous lines, we will attempt to etch the images with reduced number of regions: 50 and 100.

## Result 

Although the regions are larger and hence the lines are longer, the resulting images lose some features in the image.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/96389622-83d11000-117e-11eb-8d51-a3511f37ccde.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/96389676-e9bd9780-117e-11eb-8314-60b647e70023.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/96389693-f7731d00-117e-11eb-9b91-2ecc01c3da42.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/96389761-399c5e80-117f-11eb-9d48-375b63339ca0.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/96389772-4620b700-117f-11eb-8872-9e3dff96a266.png">



# Extra long lines

We want to merge lines such that they appear continuous across multiple regions.

## Current approach

Currently we pair the end points that are closest together along an edge.  We average the end points and then set the end points to the average location.

## Desired approach

To make the lines appear continuous across several regions, we will make the following modifications to the process.
1. The first option is to merge the closest point pairs.  This has the consequence of leaving some lines dangling.
2. The second option is to merge all closest point pairs.  This has the consequence of leaving no dangling lines.

## Bridson_Common.findClosestIndex()

This is the current method that finds the two closest end points.

## Let's pair all endpoints

Write a method to pair all endpoints.





