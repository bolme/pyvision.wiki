PyVision has been installed and tested on most systems.

## Download



## Dependencies

PyVision requires some standard scientific and computer vision python libraries to run correctly.  It is currently tested on Python 2.7 but it will probably work with Python 3.0 and above with only a little modification.

These packages are required:
* Python 2.7
* Numpy
* Scipy
* OpenCV (2.4 or later)
* Pillow

## Installation

### Virtual Box

### MacOS X

[MacPorts](http://www.macports.org) is recommended for getting the dependencies needed for PyVision.

### Ubuntu

All dependencies can be obtained with the apt package manager in Ubuntu 14.04 LTS.  PyVision should also work with most other modern flavors of linux as long as the dependencies are installed correctly.

### Windows

PyVision works well with [PythonXY](http://code.google.com/p/pythonxy/).  The easiest way to get things running is to do a full install.

### Other Systems

PyVision has been tested and runs on the following embedded development boards.  Installation is similar to Ubuntu 14.04 LTS:
* Raspberry Pi (Ubuntu)
* Pandaboard (Ubuntu)
* NVidia Jetson Tk1 (Ubuntu)

## Setup
For PyVision to work correctly the pyvision package needs to be in your python path.  Since I actively develop python I typically modify the PYTHONPATH environment variable to point at `pyvision/src` in the git repository.  It is also possible  to copy the `pyvision/src/pyvision` directory into your site packages directory.

If it is set up correctly you should be able to open a python interpretor run the following commands to  do some simple tests. 

    import pyvision as pv
    pv.test()

You can also try displaying an image to make sure that OpenCV HighGUI is installed correctly.

    import pyvision as pv
    im = pv.Image(pv.BABOON)
    im.show()

