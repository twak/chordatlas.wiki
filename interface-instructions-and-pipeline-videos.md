User interface hints:

1. here are some [data sets](http://geometry.cs.ucl.ac.uk/projects/2017/bigsur/data/). 
1. go `file`, `open...` and select the `tweed.xml` file in the root of the unzipped data set.
1. select the layer `panos`, then click `download` to fetch the panoramas from google. watch the command line for progress. this will take up a bunch of disk space (5mb per image).
1. it will write a file `.tweed_config` into your home directory; this is the only state it creates outside of the data folders.
1. look at the command line for feedback (some operations like finding profiles or features are slow, and don't have progress bars)
1. use left mouse drag + `W` `A` `S` `D` keys to navigate the 3D view
2. arrow keys change brightness and camera speed, page up and page down control fov
1. right mouse button selects things in the 3D view. for example right clicking on a block with the select tool will import the corresponding 3D mesh if it exists.
1. intermediate results (meshes, rendered images, and detected features) are written to the project's data diretory. some of these (in the `scratch` folder) are deleted when you quit.
1. you can edit the visiblity of different layers with the layer-list check boxes

Rough videos showing various convoluted UI paths for obscure use cases:
1. [introduction to the ui](https://youtu.be/Jz8q09r-RFg).
1. [a pipeline to import obj files to the skeleton format](https://youtu.be/aJek-uGjyc0) so we can run FrankenGAN etc...
1. [projecting a panorama onto a mesh](https://youtu.be/pHMRRZ6hbmo). This shows the panorama and obj mesh pipeline for reprojecting panoramic images onto building meshes.
1. [loading panormas into chordatals](https://youtu.be/CP14x38zYVw) and rendering orthographics on facades. 
1. [using the an early prototype of the frankenGAN style interface](https://youtu.be/vNLR8g3MlNU).
1. [setting up the build's plugins (ServiceManager) in intellij](https://youtu.be/SRc9lHcx2HY)