The code in this script has been heavily commented with the goal of being easy to understand. That being said, we didn't know python ourselves when we wrote this. It is written more as a top-to-bottom script MATLAB style than a proper object-oriented program. 

### Scan Values

Below is a screenshot of the `scanvals` variable as viewed within the Spyder IDE:
![scanvals](https://i.imgur.com/IGfPVR3.png)

Scan data is stored as a 2D numpy array. Each row represents one point in the lidar scan. Any additional attributes for the points are added in the form of a new column. The data layout is as follows:

Column 0: Scan intensity - this is the intensity of the reflected laser. The RPLIDAR returns a value of 47 for perfect reflections and a value of 0 for beams that never returned to the sensor. All points with a value of 0 are thrown out in the getScan method.

Column 1: Angle - This is the radial angle at which the RPLIDAR scanned this point. This value ranges from -180 to 180.

Column 2: Range - This is the distance of the point from the sensor to the detected point in milimeters.

Column 3: Segment - This is a calculated value not returned by the sensor. Our segmenting algorithm attempts to distinguish groups of points from each other. Points that share the same value in column 3 belong to the same segment. When `scanvals` is created, all points are given a value of zero on this column. The segment values are calculated in a later method, `segment` or `splitseg`. 

###Segmentation

Segmentation is an important task in object detection. In order to distinguish features from each other, groups of points must be separated form each other. There are many approaches to this problem, some more appropriate than others depending on what type of features the user wants to detect. 

In this script, we take a simplistic approach: given a set of points and a threshold value `segthreshold` (default 150), we ascend through the scan values and increment the segment number every time the next point is more than 150mm farther or closer to the sensor than the previous point. Observe the relationship between the values in Column 2 (Range) and Column 3 (Segment) in the screenshot above.