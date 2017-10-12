Once the program run, you will see the steps 1 to 4 on the left that you have to do. 

[[/images/PT/left_tab.png]]

First, select an image to process. Second, configure calibration settings (optional). Third, add how many boxes you want. Finally, select peak locations in each box. For each folder, you just need to do it once on the first image. When another image in the same folder is processed, all these settings will be used.

### Adding Boxes
To add a box, you have to click on "Add A Box" button, and draw the box on the image. If the height of the box is smaller that its width, this box is horizontal box. Otherwise, it's a vertical box. 
<br/>[[/images/PT/draw_box.png]]<br/>
Once a box is added, there's a new tab created. You can add how many boxes you need by repeatedly adding a box. The box number will be written on the image and its information will be displayed in its tab.
<br/>[[/images/PT/boxes.png]]<br/>

### Select Approximate peak locations
To select approximate peak location, you can just click on the button, select them in the box and click "Done". When you select a peak, the program will automatically select its opposite side.
<br/>[[/images/PT/image_select_peaks.png]]<br/>
If there are multiple boxes overlapped, it's better to select the peak locations in the box tab.
To select peaks in the box tab, you can go to that box tab and select peaks by pressing "Select Peaks" button, then select them on the 1-D projection on the left and press "Done".
<br/>[[/images/PT/box1_select_peaks.png]]<br/>
When peaks in a box is selected, the program will process image by these [steps](https://github.com/biocatiit/musclex/wiki/Projection-Traces-:-How-it-works) to get all results