This guide will talk you through the compilation of 3dfier on Windows 10. It has been tested with 3dfier version 0.9.7 and Windows 10 Pro 64-bit.

# 1. Running installers
First you will need to download and install in their default directorties:
1. [Visual Studio Community 2017](https://www.visualstudio.com/downloads/). Install at least the C++ part.
1. [CMake](https://cmake.org/download/), pick the `Windows win64-x64 Installer`. Add it to the PATH variable during installation.
1. [Boost precompiled binaries](https://sourceforge.net/projects/boost/files/boost-binaries). I picked the latest version (`boost_1_66_0-msvc-14.1-64.exe` at the time of writing).
1. [OSGeo4W](https://trac.osgeo.org/osgeo4w), again 64-bit. From this package you will need to install at least GDAL, liblas and laszip (v1).

# 2. Compilation of dependencies
Next, we need to download and compile CGAL and Yaml-cpp. 

## Yaml-cpp
First download [yaml-cpp](https://github.com/jbeder/yaml-cpp/releases) and extract to e.g. `C:\deps\yaml-cpp`. Then open a Command prompt (prest Windows+R, type cmd and press enter) and navigate to the yaml-cpp directory:
```
cd C:\deps\yaml-cpp
```
Generate the Visual Studio build files with
```
mkdir vs_build
cd vs_build
cmake .. -G "Visual Studio 15 2017 Win64"
```
Then open the Visual Studio file `YAML_CPP.sln`. Set the solution configuration to `Release` in the main toolbar. Then right click `yaml-cpp static md` in the Solutions Explorer and click `Build`.

## CGAL
Download the [CGAL](https://github.com/CGAL/cgal/releases) source (e.g. `CGAL-4.10.2.zip`). And extract to `C:\deps\CGAL`. 
Then download [gmp](https://www.dropbox.com/s/okbl2nvdj36y31i/gmp.zip?dl=1) and extract it to `C:\deps\CGAL\auxiliary`.

Navigate to that directory in the command prompt:
```
cd C:\deps\CGAL
```
And use cmake to generate the Visual Studio project:
```
cmake . -G "Visual Studio 15 2017 Win64" -DBUILD_SHARED_LIBS=OFF -DBoost_USE_STATIC_LIBS=ON
```
Now open the `CGAL.sln` file. Set the solution configuration to `Release` and compile (`Build > Build Solution`).

# 3. Set environment variables
Go to `Configuration Panel > System properties > Advanced > Environment Variables...` and add the following variables. Note that the version numbers may be different for you!
* `OSGEO4W_ROOT`=`C:\OSGeo4W64`
* `BOOST_ROOT`=`C:\local\boost_1_66_0`
* `BOOST_INCLUDEDIR`=`C:\local\boost_1_66_0`
* `BOOST_LIBRARYDIR`=`C:\local\boost_1_66_0\lib64-msvc-14.1`
* `LIBLAS_ROOT`=`C:\OSGeo4W`
* `LASZIP_ROOT`=`C:\OSGeo4W`
* `YAML-CPP_DIR`=`C:\deps\yaml-cpp`
* `CGAL_DIR`=`C:\deps\CGAL`

# 4. Compile 3dfier
We are almost there. Download and extract the appropriate version or branch from the [github page](https://github.com/tudelft3d/3dfier). Then download [these Visual Studio project files](https://www.dropbox.com/s/uurperh2c5d3ekb/3dfier_vs_build.zip?dl=1) and overwrite the files in the `3dfier\vs_build\` directory. Open `3dfier.sln` and click `Build > Build Solution`.

# 5. Gather the required DLL's for `3dfier.exe`
The previous step should have generated an executable file: `3dfier\vs_build\x64\Release\3dfier.exe`. However, if you try to run it you will probably get an error about some missing dll. 

To fix this, copy `3dfier.exe` to a new directory and then copy all the required DLL's to the same directory. Most DLL's can be found in `C:\OSGeo4W64\bin`. `libgmp-10.dll` can be found in `C:\deps\CGAL\auxiliary\gmp\lib`. If a DLL does not work try replacing it with one from an [official](https://github.com/tudelft3d/3dfier/releases) binary 3dfier release.

If all is good you should now be able to run 3dfier! 🎉

# Help, Visual Studio complains that some file can not be found!
Check whether the directories and files specified in the environment variables are correct. Also check these places in Visual Studio:
* the include folders in `Project > Properties > C/C++ > General > Additional Include Directories`
* the library folders in `Project > Properties > Linker > General > Additional Library Directories`
* the libraries files in `Project > Properties > Linker > Input > Additional Dependencies`

Make sure each directory or file exists on your drive. For example: you may need to change a version number somewhere.