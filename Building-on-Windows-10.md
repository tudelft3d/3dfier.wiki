To get 3dfier (as of nov 2016) running on a Windows 10 64-bit machine the following works:

```
1. Download and install Boost precompiled binaries https://sourceforge.net/projects/boost/files/boost-binaries (Visual Studio 2015, 64-bit; boost_1_62_0-msvc-14.0-64.exe)
2. Download and install OSGeo4W64 https://trac.osgeo.org/osgeo4w/
3. Compile and install your own copies of Yaml-cpp and CGAL
4. Set the path to the include folders in Project->C/C++->General->Additional Include Directories
5. Set the path to the boost binaries in Project->Linker->General->Additional Library Directories
6. Set the path to the the libraries in Project->Linker->Input->Additional Dependencies
7. Build solution
```