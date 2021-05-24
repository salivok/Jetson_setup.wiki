# Install Nvidia SDK
## Install python 3.6
* only this version works because of compatibility issues
> sudo apt-get update  
> sudo apt-get install python3.6

## NUMPY
* Only works with specific version because of compatibility issue
>  pip3 install numpy==1.19.4
##  OpenCV
*  part of SDK, already installed
## Tensorflow
* Installed from Jetson Zoo
* https://elinux.org/Jetson_Zoo
## Hello Ai, pytorch, tensorflow (realsense)
* installed from source (next part) 
## Librealsense building From Source
* Ubuntu 14.04/16.04/18.04
* Ensure apt-get is up to date
  > sudo apt-get update && sudo apt-get upgrade
* Make sure python3.6 is intalled
  > sudo apt-get install python python-dev   
or  
  > sudo apt-get install python3 python3-dev
* Run the top level CMake command with the following additional flag -DBUILD_PYTHON_BINDINGS:bool=true:
  > git clone  
  > mkdir build  
  > cd build  
  > cmake ../ -DBUILD_PYTHON_BINDINGS:bool=true -DPYTHON_EXECUTABLE=[full path to the exact python executable} (python3)  
  > make -j4  
  > sudo make install  
*  update your PYTHONPATH environment variable to add the path to the pyrealsense library
> export PYTHONPATH=$PYTHONPATH:[full path to the exact python executable}
* Alternatively, copy the build output (librealsense2.so and pyrealsense2.cpython-35m-arm-linux-gnueabihf.so) next to your script.
* Currently stuck at this part
> copy librealsense2.so pyrealsense.so to usr/lib/python3/pyrealsense2