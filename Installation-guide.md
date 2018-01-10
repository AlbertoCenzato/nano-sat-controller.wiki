### Installing using the script (suggested)
Using the script the installation procedure should be easy.  
Simply clone the repository into the Raspberry (internet connection required of course) with command:

`git clone https://github.com/AlbertoCenzato/nano-sat-controller.git`

Then enter the repository folder

`cd nano-sat-controller`

and execute the script

`./scripts/compile.sh`
 
if it does not start probably you should change the permissions:

`chmod u+x ./scripts/compile.sh`

then try running the script again, this time should work.

Compiling from source takes a while. If OpenCV is not installed in the system it will be downloaded, compiled and installed; it could take several hours.

Once the script has finished you will find NanoSatelliteController.exe in /home/pi/NanoSatController

### Installing using CMake
`git clone https://github.com/AlbertoCenzato/nano-sat-controller.git`  
`cd nano-sat-controller`  
`mkdir build`  
`cd build`  
`cmake -DCMAKE_BUILD_TYPE=Release ..`  
`make -j3`

In build folder you will find NanoSatController.exe. If you move it in another directory somewhere else remember to put in that same directory the [resources](https://github.com/AlbertoCenzato/nano-sat-controller/tree/master/resources) directory