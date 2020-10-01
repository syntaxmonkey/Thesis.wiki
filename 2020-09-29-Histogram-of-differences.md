# Histogram of differences

Leading up to this point, we have been calculating the CIELab colour difference between the two adjacent regions.  We would collect all these values and generate attraction thresholds and repulsion thresholds based on some selected percentile.  We had assumed some level of normal distribution for the difference values.  This assumption is incorrect.  As we see below, the histogram of differences is quite skewed towards the zero.

1. How do we adjust for this?  What should the percentiles be?


Here are the distributions for three test images:

### Chair

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94512101-3d286f80-01e9-11eb-9a7d-6b40a98b862c.png">

<img width="576" alt="image" src="https://user-images.githubusercontent.com/18120151/94512115-46194100-01e9-11eb-91d7-7527272aa08c.png">

<img width="571" alt="image" src="https://user-images.githubusercontent.com/18120151/94512130-4fa2a900-01e9-11eb-9c6f-1055d5278118.png">


### Simple Triangle

<img width="598" alt="image" src="https://user-images.githubusercontent.com/18120151/94513052-b628c680-01eb-11eb-9137-ca4f871a1ee2.png">

<img width="479" alt="image" src="https://user-images.githubusercontent.com/18120151/94513080-c80a6980-01eb-11eb-8a27-c2cf555faa8e.png">

<img width="567" alt="image" src="https://user-images.githubusercontent.com/18120151/94513284-541c9100-01ec-11eb-8d95-eef730f27ea6.png">

### Horse

<img width="501" alt="image" src="https://user-images.githubusercontent.com/18120151/94513400-9b0a8680-01ec-11eb-8a4a-a13aa99c6edc.png">

<img width="604" alt="image" src="https://user-images.githubusercontent.com/18120151/94513427-a78edf00-01ec-11eb-88b8-ee003b466ab0.png">

<img width="574" alt="image" src="https://user-images.githubusercontent.com/18120151/94513489-ce4d1580-01ec-11eb-911f-91fd49d27d48.png">


Based on this information, we are utilizing using the bin edges as the thresholds instead of percentile.

