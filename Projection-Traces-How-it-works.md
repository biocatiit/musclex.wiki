When an image is selected, if the image has ever been processed with the same version of the program, the cache will be downloaded, so the image won’t be processed again. Users need to specify boxes and peaks to trigger image processing. If boxes and peaks were specified on an image, all other image in the same folder will use these boxes and peaks too.

## Image processing
The program will process an image by going through multiple processes in the order. (This assume that boxes and peaks are specified already)
### 1. Get 1-D Projection in boxes
In this process users just sum all pixel intensities vertically or horizontally depends on box's shape. 

[[/images/PT/1dproj.png]]
### 2. Fit Model
To fit the model, you need to specify approximate peak locations. This model will try to fit a Gaussian model to every peak and other 3 Gaussians at the center. These 3 Gaussians at the center are overall background, meridian background, and meridian peak. Therefore, the results will be as image below. Overall background is the blue area, meridian background is the yellow area and meridian peak is the red area. The green line is all fitting results including all peak Gaussians while the red lines are peaks' centers after fitting.

[[/images/PT/fit_bg.png]]