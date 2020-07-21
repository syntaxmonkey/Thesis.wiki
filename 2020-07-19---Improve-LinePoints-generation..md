TODO:
1. We currently plot the vertical lines on the original Mesh. We need to draw the vertical lines on the flat Mesh. We need to convert the LinePoints from the original Mesh coordinates into the flat Mesh coordinates.
2. Utilize the intersection of the Mesh with the vertical lines as the LineSeed points.  Current implementing a line walk with small increments.  May be able to utilize the following approach: https://stackoverflow.com/questions/28766692/intersection-of-two-graphs-in-python-find-the-x-value

## Drawing Vertical lines on Flatten Image

Can now transfer the LineSeeds to the Flatten Image and Draw the Vertical lines.  Although the lines are relatively well distributed throughout the Flattened Mesh, the Generated Mesh has regions that are not covered. 

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87896945-c9fbc380-ca17-11ea-92ef-dc672e5b9344.png"/>

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87896954-d253fe80-ca17-11ea-9e85-e003e1fd8756.png"/>

## How do we improve coverage?

1. We could generate the LineSeeds in such a way that every triangle has at least one line through it?  Could be an expensive process.  Could also result in overly dense.  May result in an optimization problem.


## How many regions do not generate trifinder?

Running diagnostics to determine the number of regions that fail trifinder generation.

Was able to generate some diagnostics to determine how many regions can successfully produce a trifinder.
Total regions: 45
Regions with successful trifinder: 37
About 82% can generate trifinder.


## Creating graph for adjacent triangles: 
![image](https://user-images.githubusercontent.com/18120151/88105697-515d4a00-cb72-11ea-9dad-214c37ea08ae.png)




