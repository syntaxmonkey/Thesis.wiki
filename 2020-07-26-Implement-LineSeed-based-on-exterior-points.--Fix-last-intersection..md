# Vertical Lines based on Exterior points

We can now draw vertical lines starting from the exterior points. The following screenshots illustrate the results of drawing vertical lines on the Flat Triangulation and transferring to the Generated Mesh.  When drawing the vertical lines, we the by a static amount.  As a result, the lines that run through the high triangle density areas still do not cover the whole image.  The line density is greater in the regions with higher density triangles.  This property may help to preserve the contours in the high density triangle areas.

<img width="819" alt="image" src="https://user-images.githubusercontent.com/18120151/88492459-f2844000-cf78-11ea-96b7-178696db11ce.png">

<img width="661" alt="image" src="https://user-images.githubusercontent.com/18120151/88492464-f6b05d80-cf78-11ea-8554-dc3d2257b652.png">

# Drawing the vertical lines by finding where a reference line intersects with the triangle edges.  Will place a point at each intersection.

Using the following approach to determine which edge intersects with reference line: https://www.kite.com/python/answers/how-to-check-if-two-line-segments-intersect-in-python

## Draw the first intersection

Using the exterior points, we can now draw a line to the first edge intersection.  The vertical lines alternate between magenta, white, and red.  The containing triangle is highlighted in bolder yellow lines.


<img width="637" alt="image" src="https://user-images.githubusercontent.com/18120151/88499598-5831f580-cf94-11ea-8ddf-9c271213c3df.png">

<img width="813" alt="image" src="https://user-images.githubusercontent.com/18120151/88499609-5cf6a980-cf94-11ea-8055-f5553b2674ee.png">


## Drawing next intersections

Not completely working yet.  For some reason, the lines terminate prematurely.  There is a logic problem in the FindNextIntersection or the data structures.

TODO:
1. Fix defect on the last edge intersection.
2. Merge the regions back together.  
2a. Once working, try out the full merge on several images.
2b. 
3. BFF still consistently fails in some cases.  Try expanding the Mask for each attempt.


4. Generate hatching?  Line density can be based on intensity of the region.
4. 

5. Thesis template: http://gigl.scs.carleton.ca/codefiles
6. Potential alternative approach to line intersection detection: https://gist.github.com/danieljfarrell/faf7c4cafd683db13cbc


# Fix defect on the last edge intersection.

We will try detect the last edge intersection.  Once we detect the last edge intersection, we will reduce the length to 99% of the actual length.  Will need to test out some values.

Now the functionality is working.  The vertical lines on the Flat Triangulation now go from edge to edge.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/88755256-bbf02600-d12e-11ea-83b3-c27a690c9b8c.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/88755264-c1e60700-d12e-11ea-8f7c-386683933e98.png">

# Rotating the original image CW 90

Can now rotate the original mesh Clock Wise 90 degrees.  The contours lines are also rotated.

<img width="673" alt="image" src="https://user-images.githubusercontent.com/18120151/88990176-4bbadf00-d2ab-11ea-9bbe-f9625cf1d18a.png">

<img width="843" alt="image" src="https://user-images.githubusercontent.com/18120151/88990241-760c9c80-d2ab-11ea-89be-f5079024cb70.png">