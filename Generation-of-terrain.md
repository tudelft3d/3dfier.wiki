3dfier is not able to create a terrain from a point cloud without the availability of polygon files describing terrain. The solution is to create a polygon of the area of interest or extent of the point cloud and save this as a shapefile. 

Next step is to perform a symmetrical difference between the terrain and the building polygons to remove the buildings from the terrain (See http://grindgis.com/software/qgis/basic-editing-tools-in-qgis -> D. Symmetrical Difference). 

Now add the resulting file as terrain class in the configuration. 

This solution is related to issues [#14](https://github.com/tudelft3d/3dfier/issues/14) and [#48](https://github.com/tudelft3d/3dfier/issues/48).