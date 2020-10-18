In the current implementation, the lines span a single region.  We make attempts to "merge" lines between regions.  However, the seams between the regions, the connection points between the lines are still very much visible.  

We will attempt to merge the lines such that they are continuous across multiple regions.  Also, instead of simply connecting the lines between different regions, we will attempt to redraw the lines through each region.


