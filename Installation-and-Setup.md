## Assumed skills
This guide assumes you know how to install software, how to edit text files, basic use of ImageJ, and the basics of XML.
## If you have not done so already
First, install Python 3.5 or later on your computer using your preferred method.
Second, install Fiji on your computer.
Third, install the numpy, pandas, and matplotlib python libraries on computer.
## Install
Download the repository to your computer, and unpack it to the folder where you want the program installed
## Create regions of interest (ROI s)
* Open Fiji
* Go to Analyze/Tools/ROI Manager
* Start the ROI Manager
* Create and add each ROI to the ROI Manager
* In the ROI Manager, click More > Save
* Save the ROI s as a zip archive
* **Remember the zip archive's filename**

## Set up
### Configuring settings in the file "info.xml"
Using a text editor, open info.xml and complete the following edits:
* Change the contents of the "csv" element to be a filename ending in ".csv" where you want the program to store plant measurements.
* Change the content of the "images" element to the folder containing the image sequence you want to analyze using the pipeline.
* Change the contents of the "ROI_archive" element to the filename you saved the ROI set from the _Create regions of interest (ROI s)_ step as.
* Change the content of the "imagej" element to the folder containing Fiji on your system (Fiji is the version of ImageJ I used)
* Change the content of the "bg" element to the following: Parenthesis around the top_left x coordinate of a rectangular background region (bx), the top_left y coordinate of a rectangular background region (by), the width of the rectangular background region, and the height of the rectangular background region.
* Change the content of the "bgcsv" element to a filename ending with ".csv" where you want the program to store averages of the background region.

Note that all folders and filenames are fully qualified paths and use forward slashes. Make sure to use this convention to ensure the program's correct operation.

### Defining groups in the "groups.xml" file
Open groups.xml. Look at the existing "group" elements to see how they are arranged. Delete the out of the groups.xml file. For every group of plants you have, create a group element, where each group's "number" element is a unique integer, the "lower" element is the index of the first member in the group in the file at the filename in info.xml at "ROI_archive," (referred to herein as the ROI archive, more on that later), and the "higher" element is the index of the last member in the group in the ROI archive.

### Make the pipeline match your system
Finally, open the main.py file, and find the string "ImageJ-linux64". If you are using a 32 bit computer, replace the 64 in the string with 32. If you are using a windows computer, replace the "linux" in the string with "win".

### Complete
You have now installed the pipeline!

