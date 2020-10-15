A lot of time is spent calling BFF to transform our regions into flattened regions.  We can save the region mesh and flattened mesh for later use, thereby reducing future execution time.

# Python Pickle

Python has a built in module that can save objects to file.  We will utilize this module: https://stackoverflow.com/questions/4529815/saving-an-object-data-persistence.

1. Use Pickle to save an Object.
   - Can save a List to file.
2. Load the Object from file.
   - Can load the List object from file.
3. Canonicalize filenames.
   1. SLIC0
   2. Compactness
   3. Number of regions
   4. Semantic Segmentation percentage
      - The solution accounts for segment count, compactness, attract threshold, semantic segmentation type, and semantic ratio.
4. Integrate with existing code.  What is the best location for saving objects to file and loading them back in?
   1. Complete as possible?  This will save the supporting objects as well as the lines.
      - This has the advantage of reloading a specific run.  It also means that we do not have to regenerate many of the data structures.  However, it means that we have to clear a bunch of information if we modify the algorithm.
   2. Save only the Mesh objects?  The BFF flattening takes the longest amount of time.  If we save this information and reload that, it rest of the processing should take minimal time.  Also, we are also still modifying the algorithm in experimentation.  This would allow maximum flexibility.
      - Going to implement approach #2.  It provides the most flexibility.  Aside from BFF flattening, the rest of the algorithm runs relatively quickly.

## Results

Attempting to pickle the meshObj and flattenedMesh failed.  The error indicates we cannot pickle the Triangulation object.  

`TypeError: cannot pickle 'matplotlib._tri.Triangulation' object`

1. In the MeshObj class, the self.triangulation is the 'matplotlib._tri.Triangulation'.  May need to save the component pieces of the Triangulation instead of the object.

2. May also need to write a custom pickler.

# Python Marshal module

Potentially use the Marshal module: https://www.oreilly.com/library/view/python-cookbook/0596001673/ch08s02.html

## Results

Receiving message about not able to Marshal.

`  File "/Users/hengsun/Documents/Thesis/PycharmProjects/geodesic/Bridson_Common.py", line 198, in save_object
    marshal.dump(obj, output)
ValueError: unmarshallable object`


# Try using Dill

https://github.com/uqfoundation/dill

Testing saving a Triangulation and reloading seems to work.  Dill extends Pickle, so it is a drop in solution.  Will not test integrate in our code.


