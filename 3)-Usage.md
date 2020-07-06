There are two files in this project: RPLidar_Scan.py is the main script, while RPLFucntions.py contains a series of helper functions. We want to run the the main script.

     python RPLidar_Scan.py

Our script will open a plot in a new window. Detected points are plotted as stars. Our script attempts to divide the data into segments, indicated by alternating colors, and attempts to find lines and corners from the intersection of lines. These landmarks could be used for localization.
