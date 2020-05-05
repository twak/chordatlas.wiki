info on [frankengan](https://www.twak.co.uk/2018/09/frankengan-guided-detail-synthesis-for.html) under ubuntu.

## additional setup 

1. install [nvidia-docker](https://github.com/NVIDIA/nvidia-docker). tested on an 8gb nvidia card.
1. run the following to start [bikegan](https://github.com/twak/bikegan) in a temporary directory. :
```
mkdir input output
nvidia-docker run -v $(pwd)/input:/home/user/bikegan/input -v $(pwd)/output:/home/user/bikegan/output -it --rm twak/bikegan
```

## workflow

1. [video](https://youtu.be/Jz8q09r-RFg?t=1m32s).
1. in chordatlas' `file -> settings` menu, set the `bikegan root` to the temporary directory
1. use the house tool to create a house (right click somewhere); use the select tool to select the new house.
1. click `material`, then `joint`, then `redraw distribution` to texture the house with frankengan

[undergrad project on FrankenGAN](https://dspace.mit.edu/bitstream/handle/1721.1/123167/1129384696-MIT.pdf?sequence=1&isAllowed=y) by [leekkww](https://github.com/leekkww)