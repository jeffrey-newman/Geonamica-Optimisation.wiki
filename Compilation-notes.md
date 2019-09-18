Compilation involves ensuring a number of dependencies are available on your system, and uses CMake to manage the compilation process.

# Dependencies
Geonamica-Optimisation depends on: 
* Qt5 for the graphical user interface, 
* [parallel-nsgaII-backend](https://github.com/jeffrey-newman/parallel-nsgaII-backend) for the optimisation routine, 
* GDAL for GIS datatypes and routines, and Alex Hagen-Zankers raster libraries which provide a convenient wrapper around the gdal datatypes, and finally,
* OpenCV for the generation of output images

Parallel-NSGAII-backend, itself, depends on having an mpi installed

Also, Pugixml is used for manipulating and navigating through xml, although this is included in the source tree and compiled into the program.

# Approach to installing dependencies
The instructions below use Microsofts vcpkg system to install these dependencies on your local machine. Vcpkg is a convenient, cross platform software that manages C and C++ libraries on Windows, Linux and MacOS. Therefore, we use the one set of instructions for each platform, and save time/effort.

Instructions on setting up vcpkg on your local computer are found [here](https://github.com/microsoft/vcpkg).

Packages you will need to install are:
* boost-filesystem
* boost-system
* boost-program-options
* boost-mpi
* boost-serialization
* boost-timer
* boost-chrono
* boost-date-time
* gdal
* mpi
* opencv

You can install these by:

`PS> .\vcpkg install boost-filesystem boost-system boost-program-options boost-mpi boost-serialization boost-timer boost-chrono boost-date-time gdal mpi opencv `

`Linux:~/$ ./vcpkg install boost-filesystem boost-system boost-program-options boost-mpi boost-serialization boost-timer boost-chrono boost-date-time gdal mpi opencv `
