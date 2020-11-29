# Merged line endpoints fall outside the mesh

When we merge lines between two different regions we need to cluster line endpoints that are within a specific distance threshold.  We calculate the average position based on the endpoints in the cluster.  The cluster may contain multiple line endpoints from each side.  However, the cluster cannot support many-to-many relationship between the lines.  The cluster will support one-to-many, one-to-one, and many-to-one line merging.

