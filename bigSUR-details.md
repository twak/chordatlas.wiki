## additional requirements

info on [bigsur](http://www.twak.co.uk/2017/09/bigsur-large-scale-structured-urban.html).

to get the bigsur optimisation and window detection to run:
1. install and license [gurobi optimiser 7.52](http://www.gurobi.com/downloads/gurobi-optimizer). ensure gurobi is on your library path (`LD_LIBRARY_PATH=/path/to/gurobi/lib`) before you start chordatlas.
1. if you want to detect features (doors, windows...), install [nvidia-docker](https://github.com/NVIDIA/nvidia-docker). tested on an 8gb nvidia card under ubuntu.
1. follow the bigsur data instructions below.

here are rough-and-ready videos showing [mesh reconstruction](https://youtu.be/F1-ULudEy7I), and [working with panoramas](https://youtu.be/CP14x38zYVw).

## data

several datasets are available [here](http://geometry.cs.ucl.ac.uk/projects/2017/bigsur/data/). we don't have a license to distribute the original data used in the paper, so the GIS data has been replaced by openstreetmap, and streetview photos have been updated.

## workflow

1. unzip the data
1. start chordatlas
1. select: `file`, `open...`, then select the tweed.xml in the root of the unzipped dataset
1. select the layer `panos`, then click `download` to fetch the panoramas from google. watch the command line for progress. this will take up a bunch of disk space (5mb per image).
1. (the mesh and gis data may cover different areas. you can select the `minimesh` layer and select `load all` to show all the mesh data; and "hide all" to hide it.)
1. find a block surrounded by panoramas with mesh data; use the select tool, and right click on it to create a block mesh layer.
1. select `block` in the layer-list, and click `render panoramas` to create the 2d street-side images
1. select `block` in the layer-list, and click `find image features` to detect windows etc... with a CNN. this is slow, with limited feedback on the commandline.
1. select `block` in the layer-list, and click `find profiles`. wait for the profiles to become visible in 3d.
1. select the `profiles` layer and click `optimize` to run the optimization, and create the resulting mesh. cancelling the optimization in the pop-up will create the mesh using the current best-solution (if any).
1. the `file -> export obj` menu option will export all visible polygons
