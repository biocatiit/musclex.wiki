This program requires you to specify peak ranges, and approximate locations of off-meridian peaks if you want to get information from them. If number of frames to average is more than 1, all selected images will be averaged. The program will process the average image by going through multiple processes in the order. 

## Meridian
Required parameters : all peak ranges and names
### 1. [Find Center](https://github.com/biocatiit/musclex/wiki/Image-Processing-Functions#finding-center)
### 2. [Calculate Rotation Angle](https://github.com/biocatiit/musclex/wiki/Image-Processing-Functions#calculate-rotation-angle)
### 3. [Calculate R-min](https://github.com/biocatiit/musclex/wiki/Image-Processing-Functions#calculate-r-min)
### 4. Calculate Integrated Area
To calculate integrated area, the program will perform similar algorithm for [Equator's box width calculation](https://github.com/biocatiit/musclex/wiki/Equator-:-How-it-works#4-calculate-box-width), but it will sum the intensity along the meridian instead of equator, so the box will be vertical box. This histogram will be split into 2 histograms (Top and bottom)
### 5. Calculate start and end point for convex hull
The start point for applying convex hull will be R-min while the end point is 0.7*the minimum distance from center to image bound
### 6. Get Meridian Intensity Histograms
This process is also similar to [Equator's get intensity histogram process](https://github.com/biocatiit/musclex/wiki/Equator-:-How-it-works#5-get-intensity-histogram), but it will integrate the intensity inside the integrated area which is a vertical box (along the meridian)
### 7. Get Peaks
Because peak ranges are provided by a user, in this process, the program will just find the maximum point of each range
### 8. Calculate Baselines
After peak locations are identified, the program will calculate baseline as 50% of height of each peak. You can change these values or percentage manually through the result table in GUI.
### 9. Calculate other information
As we have peak locations, and baselines, now these information below will be calculated for each peak.

<br/>[[/images/PT/baseline.png]]<br/>

- Width : distance of 2 intersection points between peak(black) and baseline(yellow)
- Centroid : the dot product of x (distance from center) and y (projected intensity) in range of the left and right intersections. Then, divide the result by the sum of y (projected intensity) along the range.
- Area : height * width / (2.35 * 0.3989)

## Off-Meridian
If off-meridian settings are provided, the program will also go through processes below. 
Required parameters : x1,x2,x3,x4,peak 59 range, and peak 51 range.

[[/images/DC/offmer.png]]

### 10 Get Start and End points for off-meridian Convex hull
- Start point : 0.9 * start point of peak 59 range
- End point : 1.1 * end point of peak 51 range

### 11 Get Off-Meridian Intensity Histograms
There are 4 histograms will be produced from this process, Top-left, Top-right, Bottom-left, and Bottom-right. Left histograms are the vertical integrated intensity between x1 and x2 while the right histograms are vertical integrated intensity between x3 and x4. They are all split to top and bottom by using center y

### 12 Get 59 and 51 peak locations
Same process meridian's [Get Peaks](#7-get-peaks)

### 13 Calculate Baselines for peak 59 and 51
Same process meridian's [Calculate Baselines](#8-calculate-baselines)

### 14 Calculate other informations for peak 59 and 51
Same process meridian's [Calculate other information](#9-calculate-other-information)