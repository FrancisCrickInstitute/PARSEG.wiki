Welcome to the PARSEG wiki!

PARSEG (PArallelised Refinement of SEGmentations) is a workflow for the combining of segmentation maps and subsequent removal of overlapping objects. It can be utilised as either a napari plugin for graphical user interaction or as a Python API to be included in custom workflows. This document will describe both implementations.

## Getting Started
To use these scripts you need to install `napari-segmentation-overlap-filter` in a conda environment. For GUI usage, install the plugin in an environment which contains Napari. 

### Installing the plugin
Activate the your Napari environment and pip install the plugin
```
$ conda activate napari-env
$ pip install napari-segmentation-overlap-filter
```
### Downloading the scripts
Download the code into a folder where you want to run it from. All python scripts and jupyter notebooks take path to root directory containing data.

