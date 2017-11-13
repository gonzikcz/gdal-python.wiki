GDAL/OGR library is an Open Source tool to convert raster and vector geo-referenced data formats (http://www.gdal.org/index.html). 

Utility ogr2ogr uses GDAL/OGR functionality. This utility can be used to convert data from one vector format to another, like for like, in a simple way. E.g. ogr2ogr -f "ESRI Shapefile" mydata.shp mydata.tab 

As for Idrisi Vector Image, GDAL/OGR offers functionality for conversion of the geometry layers only (.vct file). The joined attribute table in MS Access is not taken into account during the conversion. Using ogr2ogr utility leaves you with only geometry layer. 

Additional functionality using library pyodbc must be added on top of the GDAL/OGR functionality in order to convert Idrisi Vector Image fully. 

Script 'gdal_vct_shp.py' provides an example function how this can be done. This is with using only GDAL/OGR and pyodbc functionality, without using the ogr2ogr utility. 
