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


## Creating **Dual of Triangulation:**
![image](https://user-images.githubusercontent.com/18120151/88105697-515d4a00-cb72-11ea-9dad-214c37ea08ae.png)

1. Generate red dot.
2. Produce vertical line based on red dot.
3. Determine which edge the vertical line intersects.
4. Place LineSeed where the vertical line intersects with the edge.
5. Based on the intersecting edge, determine the next triangle the vertical line will intersect.
6. Go back to step 3 until we are outside the trifinder.

# Generating the Dual of Triangulation

We want to create a TriangulationDualGraph.  The triangles represent the nodes while the edges represent the connections between the nodes.  Adding metadata for other uses, such as determining the outer vertices, outer triangles, and outer edges.

1. We have all the pieces: vertex points, triangles, neighbours, and edges.  We generated the points to form the Mesh.  The Neighbours, Triangles, and Edges are produced by the matplotlib.tri.Triangulation.
2. 



# Created Dual Graph

We now have the DualGraph created.  How do we test it?
1. Determine all the exterior triangles and then highlight all exterior triangles.
2. Draw vertical straight line and produce dots at all the edge intersections.
3. Pick a random triangle and highlight red.  Highlight the neighbours green.

## Can pick a random triangle to highlight.  Also highlight the neighbour triangles.

In the image below, we see that a selected triangle has a white border.  The neighbours of the of the selected triangle are highlighted in magenta.  There are also highlighted red triangles which are used to validate mesh orientation.

<img width="509" alt="image" src="https://user-images.githubusercontent.com/18120151/88390401-424ee580-cd86-11ea-8307-85041b4d36bf.png">

## DualGraph working

We can now do the following:
1. Generate list of exterior points.
2. Generate list of exterior edges.
3. Determine the triangles that are connected to a point.
4. Determine the edges that are connected to a point.

As a demonstration of the first two pieces of functionality, we are able to mark the exterior points with a blue stars and exterior edges are marked with thick magenta lines.

<img width="654" alt="image" src="https://user-images.githubusercontent.com/18120151/88470773-cca26100-cece-11ea-9158-2debf545518d.png">

<img width="677" alt="image" src="https://user-images.githubusercontent.com/18120151/88470774-d1ffab80-cece-11ea-98a2-cdf5054c424e.png">

We can display similar information on the respective flattened meshes.

<img width="821" alt="image" src="https://user-images.githubusercontent.com/18120151/88470902-48e97400-ced0-11ea-8c77-6c7ac2b1d720.png">

<img width="818" alt="image" src="https://user-images.githubusercontent.com/18120151/88470906-50108200-ced0-11ea-9c13-92a05e4fe6f7.png">