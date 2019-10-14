Compilation of this optimiser first involves ensuring a number of dependencies are available on your system. Then, CMake is used to manage the compilation process.

# Dependencies
Geonamica-Optimisation depends on: 
* A C++ compiler (perhaps goes without saying, but the instructions below will fail if you do not have one)
* Qt5 for the graphical user interface, 
* [parallel-nsgaII-backend](https://github.com/jeffrey-newman/parallel-nsgaII-backend) for the optimisation routine, 
* GDAL for GIS datatypes and routines, and Alex Hagen-Zankers raster libraries which provide a convenient wrapper around the gdal datatypes, and finally,
* OpenCV for the generation of output images

Parallel-NSGAII-backend, itself, depends on having an mpi installed

Also, Pugixml is used for manipulating and navigating through xml, although this is included in the source tree and compiled into the program. We also use Carlos Fonseca's, Manuel Lopez-Ibanev's and Andreia P. Guerreiro's hypervolume code which is also included in the source tree and compiled into the program under their GPL v2 license. 

# Obtaining a C++ compiler.
The instructions below have been tested under the following compilers
* Visual Studio 2019 Community on Windows. Make sure to install the Desktop Environment with C++ workload and the ATL/MFC components. VS can be downloaded from the internet (google for Visual Studio)
* XCode on Mac (clang). Can be installed from the App store.
* The GNU compiler chain on Linux (newer than v6) (e.g. use your system package manager). You might like to also install Eclipse CDT if you would like an IDE for modifying the code.

# Approach to installing dependencies
The instructions below use Microsofts vcpkg system to install these dependencies on your local machine. Vcpkg is a convenient, cross-platform software that manages C and C++ libraries on Windows, Linux and MacOS. Therefore, we use the one set of instructions for each platform and save time/effort (or atleast that is the theory)....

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
* boost-asio
* boost-dll
* gdal
* mpi
* opencv
* qt5

You can install these by:

`PS> .\vcpkg install boost-filesystem boost-system boost-program-options boost-mpi boost-serialization boost-timer boost-chrono boost-date-time boost-asio boost-dll gdal mpi opencv qt5 `

`Linux:~/$ ./vcpkg install boost-filesystem boost-system boost-program-options boost-mpi boost-serialization boost-timer boost-chrono boost-date-time boost-asio boost-dll gdal mpi opencv qt5 `

Note[1]::Windows:  I had to install the ATL/MFC components for visual studio to get this to work. Instructions are found here: [https://stackoverflow.com/questions/43074045/mfc-development-in-vs2017](https://stackoverflow.com/questions/43074045/mfc-development-in-vs2017)

Note[2]::Mac: Because my Mac is running High Sierra and I cannot upgrade to Mojave, I needed to install gcc from homebrew  (vcpkg requires filesystem support in c++17? not available from the apple supplied compiler but available in gcc from version 6). See [https://brew.sh](https://brew.sh) `brew install gcc@8 `

Note[3]::Mac: vcpkg also required python 3 to be installed. ` brew install python `

Note[4]::Mac: Qt5 (version 5.12.5 included in vcpkg is not compatible with MacOs 10.13 (which I am running). THerefore I installed Qt5 from the Qt supplied installer at [https://www.qt.io/download-open-source](https://www.qt.io/download-open-source)

Note[5]::Windows: Cmake's FindMPI script which runs when using cmake to generate a visual studio has issues with the x86 build which is default. Therefore, you need to get vcpkg to compile 64bit version of the dependencies, i.e., vcpkg install boost-filesystem:x64-windows boost-system:x64-windows boost-program-options:x64-windows boost-mpi:x64-windows boost-serialization:x64-windows boost-timer:x64-windows boost-chrono:x64-windows boost-date-time:x64-windows boost-asio:x64-windows boost-dll:x64-windows gdal:x64-windows mpi:x64-windows opencv:x64-windows qt5:x64-windows.

# Installing dependencies not in vcpkg
Of course, while mainstream dependencies are in vcpkg, dependencies that are more 'obscure', such as Alex Hagen-Zanker's raster library, and my nsgaii-backend are not. The source code for these need to be downloaded onto your computer. The instructions below use Git for this. But first, you need to prepare your directory structure, something along the following lines:

+ Developer
   + Raster
      + AHHZ-raster
      + AHHZ-iterator
      + AHHZ-raster_tools
      + Raster2Image
   + Optimisation
      + parallel-nsgaii-backend
         + parallel-nsgaii-backend
      + geonamica-optimisation
         + geonamica-optimisation
         + build

(i.e. have a folder tree which contains a folder for each of the dependencies)

Next, pull the source code for each into their respective folders. You will need a Git client, such as [Atlassian's Sourcetree](https://www.sourcetreeapp.com) or [Cycligent's Git Horizon](https://www.cycligent.com/git-tool). Then, clone the following repositories into the folders you have just created:
* https://github.com/jeffrey-newman/raster.git
* https://github.com/jeffrey-newman/iterator.git
* https://github.com/jeffrey-newman/raster_tools.git
* https://github.com/jeffrey-newman/parallel-nsgaII-backend.git
* https://github.com/jeffrey-newman/Geonamica-Optimisation.git
* https://github.com/jeffrey-newman/Raster2Image.git

Note, cloning can be done at the command line using git clone <repository-url> in the directory to be clones into. See [https://www.git-scm.com/docs/git-clone](https://www.git-scm.com/docs/git-clone). For a tutorial on git, including git clone, see [https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-clone](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-clone)

# Setting up and compiling
We use cmake-gui to setup the build.

## Using cmake-gui
We use cmake with the toolset file created by vcpkg so that all the dependencies installed using vcpkg are automatically found and built against. The following instructions worked for me. 

### 1. Run cmake (the command line generator, not executable) initially to set up the cache

`cmake ../my/project -DVCPKG_TARGET_TRIPLET=x64-windows-static -DCMAKE_TOOLCHAIN_FILE=-DCMAKE_TOOLCHAIN_FILE=[vcpkg root]\scripts\buildsystems\vcpkg.cmake` -G <generator>

### 2. Launch cmake-gui. 
3. Configure. 
3a Specify the generator (e.g. you might like to use Visual Studio on Windows, XCode on MacOS, and Eclipse CDT4 - Ninja on Linux, but the choice is yours depending on what IDE, if any, you like to use and have installed on your computer).
3b. Select "Specify toolchain file for cross-compiling, and give the path to your vcpkg.cmake file as per the instructions here:  [https://developerpaul123.github.io/c++/cmake/using-vcpkg-on-windows/](https://developerpaul123.github.io/c++/cmake/using-vcpkg-on-windows/)
4. Specify the location to the dependencies for the cmake variables listed (only those which you downloaded to your computer using git). See below screenshot. Check you are happy with all other cmake variables that have been specified.
4. Generate the project, and launch and compile in your IDE.


Note[1]::Windows: Cmake gave an error in configurig the build using the x86 build of MPI. Therefore, I have used the x64 triplet in vcpkg and linked against these. To do this, see: https://github.com/microsoft/vcpkg/blob/master/docs/users/integration.md#triplet-selection. I've submitted an issue on github, at [https://github.com/microsoft/vcpkg/issues/8400](https://github.com/microsoft/vcpkg/issues/8400)