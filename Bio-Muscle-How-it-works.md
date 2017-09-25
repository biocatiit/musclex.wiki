## Overview
When an image is selected, if there is an image in the same folder named “calibration.tif”, the calibration settings window will pop up (How to set calibration settings will be explained in the next section). If there’s no calibration image or it’s set already, the image will be processed automatically with the default parameters. However, if the image has ever been processed with the same version of the program, the cache will be downloaded, so the image won’t be processed again. Once the image is processed, the results of the analysis will be saved to a file called “summary.csv”. This summary file will be in the “bm_results” folder that is created as a sub-directory of the folder containing the selected file. Therefore, one folder will have one summary file. If you want to process multiple files in a folder, please select a file in that folder, and click “Process Current Folder”.

## Image processing and fitting model
The program will process an image by going through multiple processes in the order 
### 1. [Find Center](https://github.com/biocatiit/musclex/wiki/Image-Processing-Functions#finding-center)
### 2. [Calculate Rotation Angle](https://github.com/biocatiit/musclex/wiki/Image-Processing-Functions#calculate-rotation-angle)
### 3. [Calculate R-min](https://github.com/biocatiit/musclex/wiki/Image-Processing-Functions#calculate-r-min)
### 4. Calculate Box Width
The image will be rotated by the rotation angle determined above, and the area inside R-min removed as in this image. The image will be cropped by using R-min x 1.5.
 
[[/images/BM/boxwidth1.png]]

Then, the program will find the horizontal histogram from this image, calculate the background assuming a convex hull function to the histogram, and the integrated area will be selected as between the start and end point of the histogram. From the image above, the horizontal histogram was
 
[[/images/BM/boxwidth2.png]]

### 5. Get Intensity Histogram
### 6. Apply Convex hull to intensity histogram
### 7. Find Diffraction Peaks
### 8. Managing Diffraction Peaks
### 9. Fit Model

If there are some parameters that  need to be configured manually to obtain good fits, the program will run these processes again, but it will not start from the beginning. Instead, it will start from the process after the manual one. For example, if the Box Width is set manually, the program will run processes from Get Intensity Histogram to Fit Model because the center, rotation angle and r-min do not need to be recalculated.