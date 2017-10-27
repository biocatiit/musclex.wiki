There are 2 modes for Circular Projection
1. [Individual Image Mode](#individual-image-mode)
2. [Folder Mode / Batch Mode](#folder-mode)

# Individual Image Mode
When an image is selected, if there is an image in the same folder named “calibration.tif”, the [calibration settings](/biocatiit/musclex/wiki/Calibration-Settings) window will pop up. If there’s no calibration image or it’s set already, the image will be processed automatically. However, if the image has ever been processed with the same version of the program, the cache will be downloaded, so the image won’t be processed again.

To process an image, the program will go through multiple processes in the order
### 1. [Find Center](https://github.com/biocatiit/musclex/wiki/Image-Processing-Functions#finding-center)
### 2. Obtain 2D integration and 1D Radial Integration
In this process, the program will get 2D and 1D radial integration from the image by using center from the previous process. The program will use functions from [pyFAI](http://pyfai.readthedocs.io/en/latest/) to produce the integration. 2D integration will be used in process of [Finding Rings by Log Central Differences Method](#4-find-rings-by-log-central-differences-method) and 1D integration (after Convex Hull background subtraction is applied) will be used in process of [Finding Rings by Partial Integration Method](#3-find-rings-by-partial-integration-method) and [Fitting Model](#6-fit-gaussian-models-to-1d-radial-integration)
For example, if the image is<br/>
[[/images/CP/image.png]]<br/>
2D radial integration is ..<br/>
[[/images/CP/2d_int.png]]<br/>
and 1D radial integration is ..<br/>
[[/images/CP/1d_int.png]]<br/>

### 3. Find Rings by Partial Integration Method
In order to find ring locations, 2 methods will be processed, Partial Integration, and [Central Difference](#3-find-rings-by-partial-integration-method). In this process, [pyFAI](http://pyfai.readthedocs.io/en/latest/) will be used to find 1D integration of each angle range. The angle size can be specified by user. Default is 90 degrees. Here are multiple 1D integrations from each range when the angle size is 90.

[[/images/CP/partial.png]]

For each range, the program will try to find peak locations from the integration. The program will consider a peak as a ring when a peak appears at least one fourth of number of ranges. For example, if there are 8 ranges and a peak appears in 2 ranges, this peak is a ring. However, if a peak does not appear in many ranges, but its area is big, it's also considered as a ring.

### 4. Find Rings by Log Central Differences Method
In this process, the program will try to find rings by finding runs. First, 2D integration of the image will be applied by central differences and log. After that, the program will go to each column and find runs. Runs are columns which contains pixels with high value (higher than median), and those pixels have similar value. Then, the rings will be considered from grouping runs. For example,

* 2D integration<br/>
[[/images/CP/2d_int_th.png]]

* After applying log central differences<br/>
[[/images/CP/m2_log.png]]

* Finding runs (red lines)<br/>
[[/images/CP/m2_runs.png]]

* Grouping runs to rings (white lines)<br/>
[[/images/CP/m2_rings.png]]

### 5. Merge Rings
After ring locations are calculated by 2 methods above, those rings will be merged in this process. Rings with similar distances will be averaged. For example, if the first method found rings at 50, 80, 118 and the second method found rings at 82, 120, 180. The final rings will be at 50, 81, 119, 180.

### 6. Fit Gaussian Models to 1D Radial Integration
In this process, multiple Gaussian will be fit to 1D radial integration by using ring locations as initial centers of Gaussians. 

[[/images/CP/fit_peaks.png]]

After fitting, we will get ..
* Distance from center to the ring
* Standard deviation of the ring distribution in radial direction
* Area of the ring in radial direction

### 7. Find Other Ring's Properties
In this process, the program will go to each ring and obtain angular projection of the ring. 
From example above, these are 2 angular projections 

[[/images/CP/ang_proj.png]]

While x-axis is angle in radius and y-axis is intensity. Then, 2 Gaussians will be fit to the projection to find the angle, and angle range. The distance between 2 Gaussian centers is Pi.

[[/images/CP/fit_rings.png]]

Finally, we will get ... 
* Orientation angle of the ring 
* Standard deviation of the orientation angle (Angle sigma)
* Area of the ring in angular direction

After everything is processed, all results will be written to summary.csv and rings.csv. These files will be in folder cp_results which is created under image folder. Currently, in summary.csv contains name of the image, total intensity, and number of rings. In rings.csv, all rings in formation will be provided along with its fitting error. 

# Folder Mode
When a folder is selected, the program will get all image names in the folder, and check if all images are processed by checking summary.csv and rings.csv. If there are some images which have not been processed, the program will process all those images by [individual mode](#individual-image-mode) first, and then generate maps from summary.csv and rings.csv.

In this mode, you will see 4 maps, Total Intensity Maps, Angular Range Maps, Orientation and Intensity Vector Field, and Elliptical Representation. Each pixel of the maps represents an image from the folder. **The program requires a corresponding hdf file to produce these maps**

### 1. Total Intensity Maps
Total intensity from summary.csv<br/>
[[/images/CP/map_int.png]]

### 2. Angular Range Maps
Value of Standard deviation of the orientation angle (Angle sigma) of [the best ring](#the-best-ring) from rings.csv<br/>
[[/images/CP/map_ang.png]]

### 3. Orientation and Intensity Vector
Angle of [the best ring](#the-best-ring) from rings.csv as vector direction, and total intensity from summary.csv as color<br/>
[[/images/CP/map_vec.png]]

### 4. Elliptical Representation
Angle of [the best ring](#the-best-ring) from rings.csv as ellipse orientation, total intensity from summary.csv as color, and angle sigma as ellipse size<br/>
[[/images/CP/map_ellipse.png]]


***

#### The best ring 
The ring which provides the best fitting or lowest fitting error. Its fitting error and angle sigma must be less than 1. to prevent uniform rings to be displayed.