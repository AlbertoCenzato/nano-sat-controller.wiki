## Folder structure
The project contains 5 folders:
* [include](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/include): contains all the header files (.hpp or .h). These files are necessary for C++ to know which functions and classes will be defined in the source files (.cpp). The header files are the place you should start with when reading the code; they provide a brief overview of the software architecture without unnecessary implementation details; furthermore they contain the documentation for functions and classes.
* [src](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/src): contains all the source files (.cpp). These files are where the real code actually is. The first file you should look at is [main.cpp](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/src/main.cpp) (or [simple_main.cpp](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/src/simple_main.cpp) for an easy example). All the other files contain the implementation for classes and functions declared in headers.
* [resources](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/resources): it contains all the files needed by the executable at runtime, this folder should be placed in the same directory where the executable is (if you [installed](https://github.com/AlbertoCenzato/nano-sat-controller/wiki/Installation-guide) the software with [compile.sh](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/scripts/compile.sh) it is already there). For the moment the only file in resources folder is [nanosat.json](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/resources/nanosat.json), the configuration file for the executable. This file contains all the calibration parameters for controller and devices. To change this parameters you can simply modify nanosat.json and restart NanoSatController.exe, no need for re-compile.
* [scripts](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/scripts): contains all the scripts necessary for compiling the project and installing the software.
* 3rdparty: third-party libraries. Do not modify.

## Code structure
The code is divided in folders to keep the project organized. There are two main folders:
* devices
* ctrl

__devices__ contains all the code necessary to interact with actuators and sensors connected to the nano satellite (motors, coils, alignment sensor, current sensors, imu, ecc)  
__ctrl__ contains the code for the attitude controller and the sensor fusion functions


__utils__ contains all the configuration settings, the implementation of vectors and matrixes, the logger, and the user interface  
__self_test__ contains the classes used by devices for automatic diagnostics  
Finally in __test__ there are some functions used for testing the devices and their calibration


## Using the code

### NanoSat
The main class you should use is [NanoSat](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/include/NanoSat.hpp#L71); it represents the whole nano satellite. Once instantiated with a default `Settings` object it setups the connections with the devices and tests them.  
`#include "NanoSat.hpp"`  
`#include "utils/Settings.hpp"`  

`using namespace sat;`
  
`int main() {`  
`utils::Settings settings; // loads settings from default configuration file`  
`NanoSat satellite(settings.nanoSat); // initializes all connected devices`  
`// other stuff...`  
`}`

Now you can do multiple things:
* query the `NanoSat` for a specific device using its _get_ functions (e.g. `getIMU()`). If multiple similar devices are attached to the nano satellite you can specify which one you need using the axis it is attached to (e.g. `getDCMotor(Axis::X)`)
* move the nano satellite. In oder to do this pass an `Operation` to its `move()` function. An [Operation](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/include/ctrl/Controller.hpp#L55) is specified by three actuators (one per axis), an IMU and a final state to reach.
* test if all the attached devices are properly connected using `selfTest()` function.  
`std::cout << nanoSat.selfTest() << std::endl;` will print a description of the test results.
* move the nano satellite into its _home_ position calling the `performHoming()` function.

For more examples read [simple_main.cpp](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/src/simple_main.cpp) and [main.cpp](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/src/main.cpp)

### Devices
If you need to read from a specific sensor or spin a motor then the first thing to do is to get a pointer to the object of interest:  

`utils::Settings settings;`  
`NanoSat satellite(settings.nanoSat);`  
`auto motor = satellite.getDCMotor(utils::Axis::X);`  

Now that you have a pointer you can spin it:  

`motor->act(125);`

it should spin forwards at half its maximum speed.  
To stop it give it 0 velocity:

`motor->act(0);`

Every actuator (dc motors and coils) has an `act()` function that receives an input in the range [-255,+255].

To read a sensor retrieve a pointer to it:

`utils::Settings settings;`  
`NanoSat satellite(settings.nanoSat);`  
`auto currentSensor = satellite.getCurrentSensor(utils::Axis::X);`

then you can read the values:

`auto values = currentSensor->read();`

Every sensor has a `read()` function that returns a `std::vector<double>` containing sensor readings and a more specific function (usually read__DeviceName__()) that returns the values with a more precise data type. For example CurrentSensor has the function [readCurrent()](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/include/devices/CurrentSensor.hpp#L61) that returns a `float`, while Accelerometer has the function [readAccel()](https://github.com/AlbertoCenzato/nano-sat-controller/blob/master/include/devices/Accelerometer.hpp#L66) that returns a `sat::utils::Vector3f` (a three-dimensional vector of float)