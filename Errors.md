####My clip rasters aren't in output/rasters

* check if you can use the command `gdalwarp` in a terminal, if not add "C:/[...]/Qgis [nameversion]/bin" to your PATH.

path exemple : C:\Program Files (x86)\QGIS Wien\bin

* check if your files are in the same CRS

####Input layer has unsupported geometry type 
The processing plugin beta version is installed with Qgis 2.14 and prevent use of points and lines vectors

Use the stable version of processing by doing this steps : 

* Extension 

* processing 

* the available version is older than the installed version, downgrade it ? -> Yes