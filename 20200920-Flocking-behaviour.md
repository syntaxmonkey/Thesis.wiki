In the paper "Flocks, Herds, and Schools: A Distributed Behavioral Model" by Craig W. Reynolds, he describes 'boids', an animal flocking/schooling approach.

We can implement something similar for determining the direction of the lines.

The paper describes how 'boids' attempt to implement natural animal behaviour, such as velocity matching, collision avoidance, and flock centering.  We will try to implement such logic for the regions and ensure that 'similar' regions will align the direction of their contour lines.

# Flocking

We will only implement a small component of the flocking algorithm.  Unlike boids in motion, our regions are not in motion.  Our regions are defined by the following characteristics: pixels composing the region, the average colour, the average intensity, and the adjacent regions.  

For our implementation, we want adjacent regions that are 'similar' to have the same line contour directions.  This would make it easier to visually identify similar regions.

To support this, we need the following:
1. Adjacency map for each region.
2. Properties map for each region that stores: average colour, average intensity, and line direction.


### Adjacency map

We already produce an adjacency map.  We can reuse that data structure.  We generate the in the finishedImagedSLIC.

### Average region intensity

We already produce the Average intensity map.  This is generated quite early in the process: main --> SLICImage.  However, in the current process we generate the Average intensity map based on the image produced from the Semantic Segmentation mask and the original greyscale image.

This needs to be changed.  We need to utilize the original greyscale image to determine the Average Intensity Map.

** Changed to generate Intensity based on the original Greyscale image.

### Average region colour

Utilize the same algorithm for determining the average region intensity to calculate the average region colour.

** Have the average region colour.




