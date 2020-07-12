# Investigate line transfer

In the current implementation, lines transferred from the Generated Mesh (original) to the Flattened Mesh (Flat Triangulation) does not work properly.  The transferred lines appear to be jagged and in some cases the lines overlap with themselves.

We'll try several approaches.
1. Plotting through animation.  This will allow us to confirm that the 
2. Check that the indexing is correct when we create the Mesh file.
3. Check that the indexing is correct when we read the Mesh file.
4. Plot the dots compose the line.


## Plot the dots that compose the line

Plotting the points reveals that the lines do not overlap themselves, but do overlap other lines.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/87253307-3be87180-c448-11ea-9db9-ecba49f5ca5a.png">

Attempting to plot each line a different colour reveals the following:



