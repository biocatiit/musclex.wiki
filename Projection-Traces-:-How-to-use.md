Once the program is run, you will see the steps 1 to 4 that you have to do on the left menu bar. 

[[/images/PT/left_tab.png]]

First, select an image to process. Second, configure calibration settings (optional). Third, add how many boxes you want. Finally, select peak locations in each box. For each folder, you just need to do it once on the first image. When another image in the same folder is processed, all these settings will be used.

In this page, you will know about ...
1. [Adding boxes](#adding-boxes)
2. [Select Peaks](#select-approximate-peak-locations)
3. [Remove a box](#remove-a-box)
4. [Display Options](#display-options)
5. [Other Options](#other-options)

## Adding Boxes
To add a box, you have to click on "Add A Box" button, and draw the box on the image. If the height of the box is smaller that its width, this box is horizontal box. Otherwise, it's a vertical box. 
<br/>[[/images/PT/draw_box.png]]<br/>

Once a box is added, there's a new tab created. You can add how many boxes you need by repeatedly adding a box. The box number will be written on the image and its information will be displayed in its tab.
<br/>[[/images/PT/boxes.png]]<br/>

## Select Approximate peak locations
To select the approximate peak locations, you can just click on the button, select them in the box and click "Done". When you select a peak, the program will automatically select the corresponding peak on the opposite site.
<br/>[[/images/PT/image_select_peaks.png]]<br/>
If there are multiple boxes, it's better to select the peak locations in the box tab.
To select peaks in the box tab, you can go to that box tab and select peaks by pressing "Select Peaks" button, then select them on the 1-D projection on the left and press "Done".
<br/>[[/images/PT/box1_select_peaks.png]]<br/>
When peaks in a box is selected, the program will process image by these [steps](https://github.com/biocatiit/musclex/wiki/Projection-Traces-:-How-it-works) to get all results

## Remove A Box
To remove a box, you can just close its tab

## Display options
In the image tab, there are display options shown on the right. These options will not affect any processing. You can check "Boxes" or "Peaks" to be displayed on the image. You can zoom-in by pressing "Zoom in" and select the zoom in area on the image by drawing a rectangle. (You can zoom-in or zoom-out by mouse wheeling too). Also, you can select min/max intensity to see the image clearly.
<br/>[[/images/PT/image_disp_opt.png]]<br/>

In each box tab, you will see multiple check boxes in the section. You can check or uncheck whether you want to see it in the plot
<br/>[[/images/PT/box_disp_opt.png]]<br/>

## Other Options
There're several options on the bottom left in image tab. 
<br/>[[/images/PT/image_bottom.png]]<br/>
* Export All 1-D Projections<br/>
If this checkbox is checked, and boxes are added, the program will save the original 1-D projection to a text file in 1d_projections folder under pt_results which is created under the image directory. If peaks are also specified, background subtracted projection will be saved in the same folder too.
* Process Current Folder<br/>
This will process the whole images in current directory with current settings (boxes and peaks)
* Previous and Next Buttons<br/>
This will make the program go to process the next or previous image with current settings

