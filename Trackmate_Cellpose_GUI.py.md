# What is `Trackmate_Cellpose_GUI.py`
This script will take a root directory of images through a GUI input then perform Trackmate-Cellpose detection and tracking at multiple sizes and output Trackmate XML files for each image at each size. 

Within the provided directory, the code looks for TIFF files - images must be of 2D+t, the code will check image metadata then re-save file as 2D+t if it is 3D then continue with detection and tracking. 

Sub-directories are made within the root directory for each image where the Trackmate XML files for that image are outputted, the image is moved into its respective sub-directory when detection and tracking of all provided predicted object sizes are finished.
> This allows for the script to be run again, if interrupted, without executing on images which have already finished detection.

## Setting Up
### Cellpose conda environment
FIJI's Trackmate-Cellpose plugin is useless without a working Cellpose environment. Please check [cellpose](https://github.com/MouseLand/cellpose) for conda installation instructions. For Crick OnDemand users (suggested method), please see [this page](https://github.com/FrancisCrickInstitute/CALM/blob/master/Cellpose/Run_Cellpose_From_FIJI_on_OnDemand.md) for instructions.

### Trackmate-Cellpose plugin
In FIJI, go to `Help > Update...` then click on `Manage update sites` button on the botoom-left of the window. A new window containing update sites will appear, check **Trackmate-Cellpose** and restart FIJI.  

## Running `Trackmate_Cellpose_GUI.py`
To run this code, download it into a folder of your choosing and open it in FIJI. This will open a code editor where you click `Run`.

## Human Refinement of Labels