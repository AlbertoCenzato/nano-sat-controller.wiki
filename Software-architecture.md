### Folder structure
The project contains 5 folders:
* [include](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/include): contains all the header files (.hpp or .h). These files are necessary for C++ to know which functions and classes will be defined in the source files (.cpp). The header files are the place you should start with when reading the code; they provide a brief overview of the software architecture without unnecessary implementation details; furthermore they contain the documentation for functions and classes.
* [src](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/src): contains all the source files (.cpp). These files are where the real code actually is. The first file you should look at is [main.cpp](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/src/main.cpp) (or [simple_main.cpp](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/src/simple_main.cpp) for an easy example). All the other files contain the implementation for classes and functions declared in headers.
* [resources](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/resources): it contains all the files needed by the executable at runtime, this folder should be placed in the same directory where the executable is (if you [installed](https://github.com/AlbertoCenzato/nano-sat-controller/wiki/Installation-guide) the software with [compile.sh](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/scripts/compile.sh) it is already there). For the moment the only file in resources folder is [nanosat.json](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/resources/nanosat.json), the configuration file for the executable. This file contains all the calibration parameters for controller and devices. To change this parameters you can simply modify nanosat.json and restart NanoSatController.exe, no need for re-compile.
* [scripts](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/scripts): contains all the scripts necessary for compiling the project and installing the software.
* 3rdparty: third-party libraries. Do not modify.

### Code structure
The code is divided in folders to keep the project organized. There are two main folders:
* devices
* ctrl

__devices__ contains all the code necessary to interact with actuators and sensors connected to the nano satellite (motors, coils, alignment sensor, current sensors, imu, ecc)  
__ctrl__ contains the code for the attitude controller and the sensor fusion functions


__utils__ contains all the configuration settings, the implementation of vectors and matrixes, the logger, and the user interface  
__self_test__ contains the classes used by devices for automatic diagnostics  
Finally in __test__ there are some functions used for testing the devices and their calibration
