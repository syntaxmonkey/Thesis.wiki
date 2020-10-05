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


# Using histogram bins

The original implementation had assumed a normal distribution for the differences values between regions.  Based on the evidence above, the distribution actually resembles negative exponential.

This doesn't change our approach of utilizing percentiles, however, it does impact which percentiles we select.

Given the large number of regions that are similar, we want all those regions to attract.  As an approach, we will utilize the bins of the histogram.

For Attraction, any difference value in the first three bins will attract.  The values in all the other bins will repel.

# Weighted direction average

Originally we were simply averaging the directions of regions.  However, this effectively provided each region equal weighting.  A better approach is to utilize a region differentiating property.  In our case, we will utilize the intensity of the region.  Darker regions have greater weight than lighter regions.

# Attract/Repel V2

All of the changes above culminate in Attract/Repel V2.

Here are some comparisons.  The First image of the pair uses early attract/repel logic.  The second image of the pair uses Attract/Repel V2.

The second image may have regions with red lines.  The red lines indicate stable regions that have relatively high coherency.

### Horse
<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94753793-57835a00-035d-11eb-9aba-7de9e7b3654b.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94753807-5fdb9500-035d-11eb-80ff-1dac0fe08f60.png">


### Chair
<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94754056-26eff000-035e-11eb-96ce-1928bab7a533.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94754069-2eaf9480-035e-11eb-96d5-6f7ad2c7962b.png">

### Fire Hydrant
<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94754173-80f0b580-035e-11eb-9e5d-d7c7ebb13189.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94754186-864e0000-035e-11eb-8761-85dee03189b9.png">


# Drawing longest line first

In drawing lines for the region, we simply started at the first index in the list.  However, the first line was not always the longest line in the region.  For areas with that have very few, even just one line, this could result in sparse small lines.  In these sparse regions, we want to display the longest line possible.  We will still allow shorter lines, however, given that the regions are sparse, there will likely be only one line. We have made this change and it has a large impact on the sparse regions as can be seen below.

The first image contains small lines in the sparse areas.  The second image contains long lines in the sparse regions.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94830237-61e33980-03d9-11eb-81cf-f811c4c45ff2.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94830214-5bed5880-03d9-11eb-8f74-f80be9efc22e.png">


# Region Angle visualization

Now generating new visualization that better identifies the angle of each region.  We simply draw the longest line of the region.  Both images are of the same image.  The first image does not contain the SLIC region outlines while the second image does contain the SLIC region outlines.  The SLIC region outlines make it much easier to assess the appropriateness of the region angles.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94882862-1d868680-0437-11eb-9e50-d71918517d92.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18120151/94882870-2414fe00-0437-11eb-8a91-c33a9d87ba06.png">


# Refining the Attract/Repel algorithm

In the current algorithm (Attract/Repel 2), regions of lower intensity cannot update the angle of a region with higher intensity.  This introduces regions that act as blockages.  In the image below, we see there are two dark regions up the handle of the blade.  On either side of the the darker regions are lighter regions.  Since the lighter regions cannot update darker regions, the darker regions effectively become immutable.  Attract/Repel 3 will change this behaviour.  Lighter regions will now be able to update darker regions.  However, since we utilize the intensity as the weighting, the darker regions still have a larger pull.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/94997405-d56f7d00-0578-11eb-807e-4726758d8969.png">

## Results

Making that change in Attract/Repel does solve part of the problem to a certain degree.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95006006-18f3d680-05cd-11eb-8363-66273ab4501c.png">


# Allow blank regions

We try allow blank regions.  If the intensity of a region is above a certain threshold, we automatically draw no lines in that region.

## Results

The upper portion of the image is blanked.  However, the blank region is only a portion of the sky.  The blank portion of the etched image almost implies a feature boundary that does not exist in the original image.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95006209-cb2c9d80-05cf-11eb-9bfa-e136177b8ec6.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95006089-5016b780-05ce-11eb-80c4-c5c37271d1ea.png">

However, when the lighter region is removed sufficiently completely, the effect is acceptable.


<img width="400" alt="image" src="https://user-images.githubusercontent.com/18120151/95006363-dd0f4000-05d1-11eb-8c64-aec41508ae92.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95006336-902b6980-05d1-11eb-9b80-af3402821b51.png">



# Vary line width

We implement line width variation based on region intensity.

# Results

The resulting etching has thinner lines in regions that are lighter.  In combination with blank regions, the effects are more acceptable.  When blank regions were implemented full intensity lines, there was an abrupt stop to the lines.  With varying line thickness, the transition is more gradual.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95006242-49893f80-05d0-11eb-865f-2dfa1169e52e.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95006279-d7fdc100-05d0-11eb-9747-ee88ee6dd441.png">


# Vary line width without blank regions

We want to compare allowing blank regions vs not allowing blank regions.

# Results

Two things are visible.  First, images such as the horse where the background is lighter, but is not completely white, does have the desired effect.  The lighter regions are not as thick and as a result are not as visually dark.  Most of the images exhibit this behaviour to varying degrees.  The result is that the darker images are more visible.

The hands are an inverted image where the background is darker than the object of interest.  Here the contrast as is not strong.  Although the outlines of the hands are visible, the separation of the object from the background is not as pronounced.


Second, in the synthetic image of the triangle, the background has an intensity of 255.  These regions should have the thinnest lines.  However, the lines are not visible.  The drawing package has a practical limit for line thickness.  This have a similar effect as allowing blank regions.  However, as noted before, this approach is less abrupt than the allowing blank regions.  This approach has the possibility of gradually fading regions until they become blank.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95017387-0ad2a400-0627-11eb-8231-2ed578db4c00.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95017389-145c0c00-0627-11eb-8085-2ca0c42c9e87.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95017401-20e06480-0627-11eb-963d-1f8e0428524e.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95017408-2fc71700-0627-11eb-8636-a56014b8016b.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95017420-41102380-0627-11eb-93cd-160dd658a57d.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95017425-4a00f500-0627-11eb-9f33-0ec21588e39d.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/18120151/95017446-5c7b2e80-0627-11eb-8bfc-a2eb466be75c.png">


# Vary line thickness without reducing line density

Lighter regions currently experience a double reduction in coverage: reduced line density and reduced line thickness.  To produce a proper comparison, we will make the line density static.

# Results
The line with variation with constant line density works somewhat.  Perhaps the most dense regions should have more lines.  If we look at the synthetic triangle, the body of the triangle should be 0 intensity.  It should have a higher level of coverage.

<img width="1120" alt="image" src="https://user-images.githubusercontent.com/18120151/95023079-ff907000-0648-11eb-8a89-437941f85cfd.png">

<img width="454" alt="image" src="https://user-images.githubusercontent.com/18120151/95023084-07e8ab00-0649-11eb-8e34-cc460d6b97ae.png">

<img width="1024" alt="image" src="https://user-images.githubusercontent.com/18120151/95023091-0fa84f80-0649-11eb-8a5e-63e31fdafb26.png">

<img width="552" alt="image" src="https://user-images.githubusercontent.com/18120151/95023095-18008a80-0649-11eb-87ea-68774c7f26c9.png">

<img width="1114" alt="image" src="https://user-images.githubusercontent.com/18120151/95023105-25b61000-0649-11eb-96e0-1b4f6f305368.png">

<img width="554" alt="image" src="https://user-images.githubusercontent.com/18120151/95023119-32d2ff00-0649-11eb-81cb-0343a38d142d.png">

<img width="829" alt="image" src="https://user-images.githubusercontent.com/18120151/95023127-41b9b180-0649-11eb-9763-16676e9a1c95.png">

<img width="1112" alt="image" src="https://user-images.githubusercontent.com/18120151/95023138-4c744680-0649-11eb-98e2-042291a4565b.png">


# Tweak line coverage 

Regions with an intensity of zero should have near 100% line coverage.  Need to experiment to determine what value that should be.

Also should make intensity 255 have the smallest line possible.  Try using this function to determine line width: (-regionIntensity/255) + 1.01.

## Results
There varying levels of success with this approach.  The line thickness definitely has the effect of indicating darker regions.  However, in the case of the chair, it is not a very large visible difference despite the visual different in colour intensity.  Based on the synthetic triangle image, this scheme works almost perfectly.  The background regions are almost white because of how thin the lines are.  Similarly, the pineapple is well presented with the light background.

<img width="1115" alt="image" src="https://user-images.githubusercontent.com/18120151/95036271-663b7b00-0695-11eb-9f0c-83353b825d80.png">

<img width="455" alt="image" src="https://user-images.githubusercontent.com/18120151/95036287-72273d00-0695-11eb-846c-f32773089ce2.png">

<img width="1022" alt="image" src="https://user-images.githubusercontent.com/18120151/95036302-7b180e80-0695-11eb-860a-b614ed6bb7e9.png">

<img width="551" alt="image" src="https://user-images.githubusercontent.com/18120151/95036313-8408e000-0695-11eb-8e74-cd9c414e6d06.png">

<img width="1117" alt="image" src="https://user-images.githubusercontent.com/18120151/95036326-8ec37500-0695-11eb-8c3f-0e4a0773825c.png">

<img width="552" alt="image" src="https://user-images.githubusercontent.com/18120151/95036332-96831980-0695-11eb-9f2e-555c9e0ec0da.png">

<img width="832" alt="image" src="https://user-images.githubusercontent.com/18120151/95036553-4f495880-0696-11eb-9c4e-bba6a969eb10.png">

<img width="1115" alt="image" src="https://user-images.githubusercontent.com/18120151/95036575-5f613800-0696-11eb-83e4-3c428fbda94a.png">



