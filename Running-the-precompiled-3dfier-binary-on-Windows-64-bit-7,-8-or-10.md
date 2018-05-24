There exists a ready-to-use version of 3dfier [v1.0-RC2](https://github.com/tudelft3d/3dfier/releases/download/v1.0-RC2/3dfier-windows-x64-v1.0-RC2.zip) for Windows 64-bit. Note that this means that you cannot use this version if you use a 32-bit (x86) of the Windows operating system.

3dfier is a command-line utility that does not have a graphical user interface (GUI). This means you need to run it from Command Prompt.
You can do this by opening the Command Prompt and dragging the 3dfier program into the Command Prompt window. If you now press enter the 3dfier program should output:

```
3dfier Copyright (C) 2015-2018  3D geoinformation research group, TU Delft
This program comes with ABSOLUTELY NO WARRANTY.
This is free software, and you are welcome to redistribute it
under certain conditions; for details run 3dfier with the '--license' option.

ERROR: one YAML config file must be specified.

Allowed options:
  --help                        View all options
  --version                     View version
  --license                     View license
  --OBJ arg                     Output
  --OBJ-NoID arg                Output
  --CityGML arg                 Output
  --CityGML-Multifile arg       Output
  --CityGML-IMGeo arg           Output
  --CityGML-IMGeo-Multifile arg Output
  --CityJSON arg                Output
  --CSV-BUILDINGS arg           Output
  --CSV-BUILDINGS-MULTIPLE arg  Output
  --CSV-BUILDINGS-ALL-Z arg     Output
  --Shapefile arg               Output
  --Shapefile-Multifile arg     Output
  --PostGIS arg                 Output
  --PostGIS-Multi arg           Output
  --PostGIS-PDOK arg            Output
  --GDAL arg                    Output
```

If you see an error message about missing MSCVRxxx.dll instead of this text you may need to do one of the following:

* Install the [Microsoft Visual C++ 2010 Redistributable](https://www.microsoft.com/en-us/download/confirmation.aspx?id=14632): Solves the issue where the MSCVR100.dll is missing.
* Install the [Microsoft Visual C++ 2013 Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=40784): Solves the issue where the MSCVR120.dll is missing.
* Install the [Microsoft Visual C++ 2015 Redistributable](https://www.microsoft.com/en-us/download/confirmation.aspx?id=48145): Solves the issue where the MSCVR140.dll is missing.