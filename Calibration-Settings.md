When the calibration image selected, the program will try to fit a circle to the image. The center and radius will be shown above the image if the circle can be fitted.

[[/images/calibration.png|Calibration Settings]]

However, if the circle cannot be fit or the circle is in the wrong position, you can also fit the circle manually by clicking on “Set manual calibration by point selections” button. After the button clicked you will see another image at the bottom left which is the zoom area of your cursor.

[[/images/manual_cali.png|manual calibration]]

You will have to click at least 5 points on the ring position, and click Done when you finish. After setting appropriate Silver Behenate, and click OK, the image will be reprocess with a new calibration settings including center and d-spacing.

Also, you can manually set the calibration parameters which are λ, Sdd , and pixel size or fix the center location by input coordinates x,y. 

These parameters are used to calculate d<sub>10</sub> by d<sub>10</sub> = (λS<sub>dd</sub> / Pixel size)/S<sub>10</sub>