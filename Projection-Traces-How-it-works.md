When an image is selected, if the image has ever been processed with the same version of the program, the cache will be downloaded, so the image won’t be processed again. Users need to specify boxes and peaks to trigger image processing. If boxes and peaks were specified on an image, all other image in the same folder will use these boxes and peaks too.

## Image processing
The program will process an image by going through multiple processes in the order. (This assume that boxes and peaks are specified already)
### 1. Get 1-D Projection in boxes
In this process users just sum all pixel intensities vertically or horizontally depends on box's shape. 

[[/images/PT/1dproj.png]]
### 2. Fit Model
To fit the model, you need to specify approximate peak locations. This model will try to fit a Gaussian model to every peak and other 3 Gaussians at the center. These 3 Gaussians at the center are overall background, meridian background, and meridian peak. Therefore, the results will be as image below. Overall background is the blue area, meridian background is the yellow area and meridian peak is the red area. The green line is all fitting results including all peak Gaussians while the red lines are peaks' centers after fitting.

[[/images/PT/model.png]]
### 3. Get Background Subtracted Projection
We try to remove all background and center peak, so in this process, the program will remove them by using 3 Gaussians from previous step. 

Basically, the program will just subtract the 3 center Gaussians (colored) from the original projection (black line).

[[/images/PT/subtract1.png]]

Then, the result is

[[/images/PT/subtract2.png]]

### 4. Calculate all peak information
The main objective of this process is to find centroids of all peaks. In order to calculate peaks' centroids, the program needs to ...
1. Calculate baseline of each peak. By default, baseline is the half-height of the peak, but you can change it manually later. 
2. Find left and right intersection locations between projection around the peak (black) and its baseline (yellow) as below
 <br/>[[/images/PT/baseline.png]]<br/>
3. Calculate centroid by calculate the dot product of x (distance from center) and y (projection) in range of the left and right intersections. Then, divide the result by the sum of y (projection) along the range.
