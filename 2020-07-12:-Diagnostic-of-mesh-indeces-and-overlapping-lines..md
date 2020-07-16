# Investigate line transfer

In the current implementation, lines transferred from the Generated Mesh (original) to the Flattened Mesh (Flat Triangulation) does not work properly.  The transferred lines appear to be jagged and in some cases the lines overlap with themselves.

We'll try several approaches.
1. Plotting through animation.  This will allow us to confirm that the 
2. Check that the indexing is correct when we create the Mesh file.
3. Check that the indexing is correct when we read the Mesh file.
4. Plot the dots compose the line.


## Plot the dots that compose the line

Plotting the points along the lines provides additional information.  It appears most of the transferred lines do not overlap.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87253307-3be87180-c448-11ea-9db9-ecba49f5ca5a.png">

Plotting each line using a different colour and different dot marker reveals that **most** of the lines do not overlap, but there are some that do.  There may be a problem in the barycentric process.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87255889-a3a8b780-c45c-11ea-99f3-530150098a9d.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87255886-9c81a980-c45c-11ea-92da-a07f21af0f80.png">

## Take a closer look at barycentric transformation

The barycentric coordinate transformation does not appear to be working correctly.  What is the cause?

1. Mixing x-y coordinates?  **Looking at the code, we are not mixing the x-y values**.

2. Mixing the vertices?  **Looking at the code, we are not mixing the vertices**.

3. Vertices order are being rearranged in the Mesh file?

* Try rotating the vertices in the triangles during the barycentric calculations.  **Rotating the vertices in the target triangle does fix the problem: _vertices = vertices[2:] + vertices[:2]_**.  Still unclear what is causing the vertices to be rotated.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87272059-25233880-c4a3-11ea-8a9b-9e23803aec31.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87272065-2b191980-c4a3-11ea-981c-4986f8180c99.png">

**The barycentric transformation rotation changes depending on the source Mesh.  If the source is the flattened Mesh, then we need to use _vertices = vertices[2:] + vertices[:2]_.  Otherwise, if the source is the Generated Mesh, we need to use _vertices = vertices[1:] + vertices[:1]_.**


TODO:
1. Improve the line drawing algorithm.  Currently we use static values for line densities and dot densities.  This fails when the line density is greater than the triangle density.

# Improving line density

We will take the following approaches to improve line density.
1. Generate Poisson distributed points using the original mask.  This set of points will be called the LineSeed points.  When drawing vertical lines, we will use the x values from the LineSeed points for drawing the line.  
2. Vary the Poisson distrnce of the LineSeed points.  Try various multiples of the original Poisson distance.


## Generating LineSeed points

We were able to generate LineSeed points based on the original mask.  The LineSeed points were then used as the x value for the lines.

Here is a screenshot of the vertical lines plotted on the original Mesh and then transferred to the flattened Mesh.  The radius for the LineSeed points was equal to the original Mesh.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87625334-e4702d00-c6f7-11ea-95dd-1f5d7629aa6e.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87625343-edf99500-c6f7-11ea-90ff-72d436707586.png">

With the LineSeed radius set to twice the original radius we obtain the following images.
<img width="818" alt="image" src="https://user-images.githubusercontent.com/18120151/87625697-c9ea8380-c6f8-11ea-9ea8-ecf046b28766.png">

<img width="814" alt="image" src="https://user-images.githubusercontent.com/18120151/87625706-d078fb00-c6f8-11ea-97a7-0d613d809878.png">


With the LineSeed radius set to three times the original radius we obtain the following images.
<img width="808" alt="image" src="https://user-images.githubusercontent.com/18120151/87625796-0b7b2e80-c6f9-11ea-8fa4-109dc82152a0.png">

<img width="806" alt="image" src="https://user-images.githubusercontent.com/18120151/87625809-11710f80-c6f9-11ea-9907-429cd46a50c7.png">

We still have uneven line density.  To alleviate the line distribution, we can create buckets that span a specific range.  We can then enforce that each bucket only contains one line.

### Implementing buckets for LineSeed

When we implement buckets for LineSeed points, the lines are much more evenly distributed.  Here are some results when we created buckets that are 3 times the size of the original Mesh radius.

<img width="814" alt="image" src="https://user-images.githubusercontent.com/18120151/87628398-d540ad80-c6fe-11ea-9b92-a37f85c72e10.png">

<img width="819" alt="image" src="https://user-images.githubusercontent.com/18120151/87628409-dbcf2500-c6fe-11ea-9068-7bd91175c231.png">

TODO:
1. We currently plot the vertical lines on the original Mesh.  We need to draw the vertical lines on the flat Mesh.  We need to convert the LinePoints from the original Mesh coordinates into the flat Mesh coordinates.
