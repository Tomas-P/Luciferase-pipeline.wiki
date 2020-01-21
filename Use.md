This page details how to use the pipeline. 

## Preparation
The first thing needed is a data set. This data set should be a numbered sequence of 16-bit gray-scale images.
The second thing needed is a set of definitions for the experimental groups. This set takes the form of a ZIP archive produced by drawing multiple regions of interest on an image using ImageJ's ROI Manager. You will then either need a pre-existing set of regions of interest(ROIs) in the same format, or be willing to select an image from which to generate ROIs. The segmentation image should also be a 16-bit gray-scale image if used. It is also useful to know the coordinates of a region which does not contain any data, the time at which the image sequence started, and the interval of time between the capture of each image.

## Running
1. First invoke the luciferase.py file, usually by running something like `python3 luciferase.py`.
2. Then enter a folder containing only the data set into the first text box, labeled "folder with data".
3. Next, enter the filename of the experimental group definition set into the third archive labeled "experimental groups".
* After that, use the checkboxes to indicate 
  * whether you want SIFT enabled (you do unless something went wrong), 
  * the data normalized (useful if magnitude doesn't matter),
  * whether you want the pipeline to use an existing list of ROIs,
  * if you want it to generate ROIs from an image,
  * and if so, whether it should save the generated ROIs
    * If you enable generation of ROIs, you will need to have an image file name in the text box labeled "segmentation image", 
    * If you enable using existing ROIs, you need to specify an ROI archive in the text box labeled "existing rois." 
    * If you enable saving the generated ROIs, you need to specify a filename in the text box labeled "save generated rois as"
4. Then use the four number boxes with "background" in their labels to enter the coordinates of a rectangle with no data items. 
    * It uses the system of x coordinate (bx), y coordinate (by), width, and height.
    * The easiest way to find such a rectangle is usually to draw one on the image in ImageJ
5. Next, enter the start time of the image sequence into the widget labeled "start time", specifying both the hour in 24 hour time, and the minute (though 0 is an acceptable value for both).
6. After that, enter the time between image captures into the widget labeled "interval between captures"
7. Finally, click the button labeled "Done" and wait for the program to complete. Do not close any windows until the first graph appears. Close each graph to reveal the next graph. The program will exit once all graphs have been displayed.

## Post operation notes

The program not only displays graphs to the screen, but outputs certain information to the file system.
It outputs the graphs it produces to a folder called "graphs" in the folder where it is running. It also outputs spreadsheets of the different experimental groups it accumulates to a folder called "spreadsheets" in the folder where it is running. Note: It will wipe any previous contents of these folders on each run. It also outputs a file called "last_params.json" to the folder in which it is running. This file stores the parameters of the previous run of the program. These files can be used for further analysis.