# GEOWEB 2015-2016
  
Welcome to the wiki of GEOWEB class (GEO1007: Geoweb Technology) of master program Geomatics for the Built Environment of O.T. Willems and IJ.D.G. Groeneveld 
  
#Introduction 

A Web Map Service (WMS) is a standard protocol for serving georeferenced map images over the internet. The Open Geospatial Consortium (OGC) developed the WMS specification and first published it is 1999. OGC released WMS version 1.0.0 in April 2000, in the following years newer versions of WMS were released.




WMS specifies a number of different request types, two of which are required by any WMS server:[11]
GetCapabilities - returns parameters about the WMS (such as map image format and WMS version compatibility) and the available layers (map bounding box, coordinate reference systems, URI of the data and whether the layer is mostly opaque or not)
GetMap - returns a map image. Parameters include: width and height of the map, coordinate reference system, rendering style, image format

Request types that WMS providers may optionally support include:
GetFeatureInfo - if a layer is marked as 'queryable' then you can request data about a coordinate of the map image.
DescribeLayer - returns the feature types of the specified layer or layers, which can be further described using WFS or WCS requests. This request is dependent on the SLD Profile of WMS.[12]
GetLegendGraphic - return an image of the map's legend image, giving a visual guide to map elements.

 
-- what is a webmap
 
-- what is a WMS 

-- what is SLD 

-- what is SVG 

-- what is geoserver 
  
# Prerequisites 
there are 3 main prerequisites: 

1) shapefile for visualisation 

2) data of the features in the shapefile (xls/csv) 

3) license for MathWorks Matlab 
  
# Different visualisations 
The code provided can generate 3 different kinds of graphics 
  

a) temporal y-mirrored bar charts (with negative y axis showing a 2nd data field) 

-- example 

b) temporal stacked bar chart (one bar for multiple data fields) 

-- example 

c) statistical pie chart 

-- example 