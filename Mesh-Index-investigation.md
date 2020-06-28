# June 28, 2020

Currently we have the following workflow functioning.
1. Generate Mesh in Python based on Poisson disc distribution.
2. BFF the generated Mesh into a flat disc.
3. Load the flat disc back into Python.

Issue
1. There is a problem in our workflow.  The facet indices do not seem to be maintain by BFF.  Need to figure out if this problem is caused by our workflow or by BFF transformation.

TODO:
1. Generate the Mesh with coloured facets.  The colour will be based on the index of the facet.  Hopefully this will allow us to determine when the indices lose their ordering.  Create validation procedures to confirm index.
2. Vary the density map of Poisson disc generated Mesh.