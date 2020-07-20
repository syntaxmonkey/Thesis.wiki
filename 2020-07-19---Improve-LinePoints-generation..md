TODO:
1. We currently plot the vertical lines on the original Mesh. We need to draw the vertical lines on the flat Mesh. We need to convert the LinePoints from the original Mesh coordinates into the flat Mesh coordinates.
2. We want to add LinePoints to the Mesh objects.  Will make it easier to transfer between the two Original Mesh and the Flattened Mesh.
3. Utilize the intersection of the Mesh with the vertical lines as the LineSeed points.  Current implementing a line walk with small increments.  May be able to utilize the following approach: https://stackoverflow.com/questions/28766692/intersection-of-two-graphs-in-python-find-the-x-value

## Drawing Vertical lines on Flatten Image

#1. Can now transfer the LineSeeds to the Flatten Image and Draw the Vertical lines.  Although the lines are relatively well distributed throughout the Flattened Mesh, the Generated Mesh has regions that are not covered.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87896945-c9fbc380-ca17-11ea-92ef-dc672e5b9344.png"/>

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87896954-d253fe80-ca17-11ea-9e85-e003e1fd8756.png"/>
