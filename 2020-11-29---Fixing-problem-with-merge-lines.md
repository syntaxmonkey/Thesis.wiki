# Merged line endpoints fall outside the mesh

When we merge lines between two different regions we need to cluster line endpoints that are within a specific distance threshold.  We calculate the average position based on the endpoints in the cluster.  The cluster may contain multiple line endpoints from each side.  However, the cluster cannot support many-to-many relationship between the lines.  The cluster will support one-to-many, one-to-one, and many-to-one line merging.

- Average endpoints to produce new common end point.

- Average endpoint can fall outside the mesh of either region.  As a result, we perform a barycentric map from the original mesh to the flatten mesh.

- Solution - find the closest point on the mesh from the average end point.  Use this as the new end point. 
  - Need to perform this "projection" for the lines in each region.

