Once the program run, you will see an input file dialog, so you can select the file you want to process. When the processing window opened, there are 3 tabs on the top, Image, Fitting, and Results.

# Image Tab
In this tab, you will see the selected image, Display Options section, and Image Processing section, Reject check box, next button previous button, and Process This Folder button.<br/>
[[/images/BM/imagetab.png|imagetab]]<br/>

## Display Options
In Display Options section, you are able to select what you want to see in the image. All check boxes are all about displaying information in the image. In image above, 
* Center : blue dot 
* Integrated Area (Box Width) : green lines
* R-min : red dotted circle
* Histogram : white plot as original histogram and red line as fitting model
* Peaks : yellow lines

[[/images/BM/display_options.png| display_options]] 

You can also set min and max intensity for displayed image in this section. To zoom the image, you can click “Zoom In” button and select the zoom in area in the image, or using mouse wheeling in the image directly. This options in this section will not affect the image processing.
## Image Processing
In Image Processing section, you will see multiple buttons allow you to calibrate the image and set some properties manually.
### Calibration Settings
After “Calibration Settings” is pressed, there’s a window popped up. This window will allow you to select the calibration image by clicking on Browse or setting parameters manually. See [Calibration Settings](https://github.com/biocatiit/musclex/wiki/Calibration-Settings) for more details

### Set Rotation and Center
Before setting manual rotation and center, it’s better to zoom the image to the area of the diffraction because it will be easier to set these parameters correctly. To set the rotation and center, you need to click 2 positions of the image. The first one will be a diffraction peak on one side, and the second one will be the corresponding (opposite) diffraction peak on the other side as shown on the right. To cancel, press ESC.

	
### Set Rotation Angle
This assumes that the center of diffraction is correct. After the button is clicked, the program will allow users to select an angle by moving a line. Clicking on image when the line is on the equator of the diffraction will set manual rotation angle. To cancel, press ESC. (Make sure that “Fixed Angle” is not checked)


### Set Manual R-min
After the button clicked, you will see the red circle when you move the cursor around. To set manual R-min, please click on image when the circle size is the size of R-min you want as shown on the right. To cancel, press ESC.

### Set Box Width (Integrated Area)
To set the integrated area, you need to click 2 positions of the image. The first one will be the start line, and the second one will be the end line as on the right. To cancel, press ESC.

### Fixed Angle
This feature will allow users to fixed rotation angle for every image which has not been processed. After the checkbox is checked, the manual rotation angle which is set by buttons will be ignored.

### Fixed Box Width (Integrated Area)
This feature works in the same way as fixed angle, but the fixed value will be box width size or integrated area size. The start line will be centery - (fixed box width/2), and the end line is centery + (fixed box width/2)

# Fitting Tab
# Result Tab