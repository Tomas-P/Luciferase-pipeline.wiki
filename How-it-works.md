# Purpose
This page explains the algorithm the program uses to create its graph of the plants over time. It also explains why these steps are taken. This page gives a high level overview. Some details are currently omitted that could reasonably be included in future edits of this wiki. The sequence of images processed by the program to create a graph is referred to as the stack. The fact that the pipeline takes 16-bit gray-scale images as input is important, to run other image types through the pipeline you may need to convert them to 16-bi gray-scale.
# Algorithm
## Fiji steps
Processing occurs first in the context of Fiji. This provides access to many powerful tools and plugins.
### Enhancing Contrast
The program first enhances the contrast of the stack. It does by equalizing the histogram of the input stack. This has proven to be the most effective approach when dealing with the example data set I have been provided. This step is what allows the the data to be visible to both the eye and to Fiji plug-ins.
### Median Filter
The program then runs a median filter on the stack, which reduces the amount of noise in the image at the cost of a little fidelity.
### Background Subtraction
The program then runs a background subtraction on the stack. This removes excess brightness caused by the enhance contrast step, and by light emitted by plants that is reflected off of plates and surfaces near the plants.
### Registration
The program registers the stack using the Linear Stack Alignment with SIFT plug-in. This lines up plants from image to image and mitigates inaccuracies caused by movement of plants over time.
### Background measurement
The program measures the average of a user defined background region throughout the course of the stack. This information is saved in a csv file for a later program stage, then discarded
### Masking
The program creates a binary mask image using the Robust Automatic Threshold Selection(RATS) plug-in. This mask is converted from 8-bit to 16-bit in such a way that on pixels have the value of 2<sup>16</sup>-1 while off pixels have the value zero. A median filter is then run on the mask image to remove noise pixels from edge regions. The mask and stack are then combined in an AND operation, which have the effect of preserving all data pixels (all white pixels in the mask) while removing all non-data pixels (all black pixels in the mask).
### Measurements
The program sets the measurements in Fiji to area (total area), mean (average pixel value), percent area (percentage of nonzero pixels), and slice number (position in the stack where the measurement was taken). It then measures this for each ROI in a user created archive. This information is then saved to a csv file.
### Exiting Fiji
Once these steps are done, the program closes all windows in Fiji and exits the Fiji application, allowing processing to continue without user intervention.
## Python 3 steps
### Removing noise
Now that Fiji is closed, processing can continue in Python 3 land. The program reads in information from the two csv files the Fiji step wrote to. Using the %Area, Area, and Mean, the program is able to calculate what the average of each ROI at each time point is if pixels with the value of zero are removed. These pixels with value zero are the pixels marked as not data in the RATS plug-in from an earlier step. This means that they should be discounted, and they are. The reason it is possible to calculate the average of only the data pixels is the following:
1. area * mean = sum of data pixels (remember, the non-data pixels are zero now)
2. area * %area = number of data pixels (%area is the percentage of nonzero pixels)
3. sum of data pixels / number of data pixels = average of data pixels
The noise is now no longer making an impact on the data.
### Graphing
Now that the data is clean, the program uses the slice number to arrange the data so that all the information for each plant is in a list associated with that plant. Those lists are then reduced to create the group averages at each time point, which are what are graphed. The program also takes the background noise collected earlier and graphs and labels that as the background. This allows a useful comparison for the actual data.
## Complete
At this point, the program is complete and displays the completed graph.