# Mesh Index investigation

Currently we have the following workflow functioning.
1. Generate Mesh in Python based on Poisson disc distribution.
2. BFF the generated Mesh into a flat disc.
3. Load the flat disc back into Python.

Issue
1. There is a problem in our workflow.  The facet indices do not seem to be maintain by BFF.  Need to figure out if this problem is caused by our workflow or by BFF transformation.

Test 1:  Tried to start with original generated Mesh.  Apply BFF a second time to produce second flattened mesh.  Drew lines on the original Mesh and on the Flattened Mesh.
Results:  The second instance of the flattened mesh is identical to the first flattened mesh.
Order of operations: 1. Generated Poisson distribution mesh, 2. BFF flatten the mesh, 3. Draw vertical lines on flattened mesh and transfer them to original Poisson distribution mesh, 4. BFF flatten the mesh a second time, 5. Transfer the lines from the Poisson distribution mesh to the second flattened mesh.  The lines on the flattened meshes were both vertical.  This implies that BFF does maintain some order of indices.

Test 2: Double check how the workflow writes the Poisson distribution mesh to file and how we parse the flattened mesh file.
i. Verify number of faces are the same before and after BFF.  Verified.
Verifying the number of faces doesn't verify the order of the faces.

Test 3: Colour code the mesh facets.
May implement something similar to this: https://stackoverflow.com/questions/28245327/filling-triangles-in-matplotlib-triplot-with-individual-colors.

<img width="600" alt="FirstColourFlattenedMapping" src="https://user-images.githubusercontent.com/18120151/85958973-886f7f80-b967-11ea-8e1e-8563b4f48f8d.png">
<img width="600" alt="SecondColourFlattenedMapping" src="https://user-images.githubusercontent.com/18120151/85958981-8a394300-b967-11ea-8ef1-17568496113a.png">

Test 4: Create vertical lines on the Generated Poisson mesh and then transfer the lines to the flattened mesh.
This is interesting.  The vertical lines seem to be rotated and flipped on the Generated Poisson mesh.  However, when the lines are transferred to the flattened mesh, they appear to render in the proper orientation.  However, since the flattened mesh is a circle, it is hard determine.
The transferred lines still do not behave well.  The transferred lines are jagged and some actually overlap themselves.

<img width="600" alt="StraighLinesOnGeneratedMesh" src="https://user-images.githubusercontent.com/18120151/85957337-7cc98c00-b95a-11ea-92e0-a27ec95c31c6.png">

<img width="600" alt="JaggedLinesTransferred" src="https://user-images.githubusercontent.com/18120151/85957297-32e0a600-b95a-11ea-9d92-7a0b18340a73.png">

We had suspicions that the jaggedness is caused by the BFF transformation changing the index of the triangles.  If it is BFF, then it changes the triangle index consistently.  We flattened the same source mesh multiple times and obtained the same resulting flattened mesh each time.



TODO:
1. Generate the Mesh with coloured facets.  The colour will be based on the index of the facet.  Hopefully this will allow us to determine when the indices lose their ordering.  Create validation procedures to confirm index.



2. Vary the density map of Poisson disc generated Mesh.