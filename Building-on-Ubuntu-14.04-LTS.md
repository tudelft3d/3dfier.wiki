To get 3dfier (as of nov 2016) running on a Ubuntu 14.04 LTS machine the following works:

* compile and install your own copies of yaml-cpp, GDAL v2.1.0, LASZIP v2.2.0, LIBLAS and boost
* then tell cmake where to find your freshly compiled software, eg. from the root directory of 3dfier:

```
mkdir build
cd build
cmake .. 
-DLIBLASC_LIBRARY=/home/rypeters/localsystem/usr/lib/liblas_c.so 
-DLIBLAS_INCLUDE_DIR=/home/rypeters/localsystem/usr/include 
-DLIBLAS_LIBRARY=/home/rypeters/localsystem/usr/lib/liblas.so 
-DLASZIP_INCLUDE_DIR=/home/rypeters/localsystem/usr/include 
-DLASZIP_LIBRARY=/home/rypeters/localsystem/usr/lib/liblaszip.so 
-DGDAL_INCLUDE_DIR=/home/rypeters/localsystem/usr/include 
-DGDAL_LIBRARY=/home/rypeters/localsystem/usr/lib/libgdal.so 
-DYAMLCPP_INCLUDE_DIR=/home/hledoux/software/yaml-cpp/include 
-DYAMLCPP_LIBRARY=/home/hledoux/software/yaml-cpp/build/libyaml-cpp.so
```
(here the self-compiled dependencies were installed to `/home/rypeters/localsystem/`)