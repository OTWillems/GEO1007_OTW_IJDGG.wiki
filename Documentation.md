# GEO1007: Geoweb Technology

Welcome to the wiki of the project done for the course GEO1007: Geoweb Technology of the TU Delft as part of the MSc Geomatics for the Built Environment.

This page provides information about the project, while the User manual provides technical information on the code used for the project.

Date: 01-06-2016  

IJ.D.G. Groeneveld & O.T. Willems

  
#Introduction

The need for geospatial data is ever increasing, nowadays people would like to access all kinds of map via the world wide web. In order to provide these webmaps different protocols and services have been developed. This project investigates how to display statistical information on a webmap. To create the webmaps the Web Map Service (WMS) protocol will be used, the statistical information on the webmap will be presented through Scaleable Vector Graphics (SVG). GeoServer will be used for creating and displaying the webmap, in addition a Styled Layer Description (SLD) will describe how the webmap should look like.

**WMS**   
A WMS is a standard protocol for serving georeferenced map images over the internet. The Open Geospatial Consortium (OGC) developed the WMS specification and first published it is 1999. OGC released WMS version 1.0.0 in April 2000, in the following years newer versions of WMS were released.
WMS specifies a number of request type, two of them are required by any WMS server:
* GetCapabilities: the request returns the parameters of the WMS, such as the map image format, WMS version, and the available layers with their specific map bounding box, Coordinate Reference Systems (CRS), Universal Resource Indentifier (URI) of the data.
* GetMap: this request returns a map image. Parameters of this request include the width and height of the map, the CRS, the rendering style, and the image format.

Request types that WMS providers optionally can support are:
* GetFeatureInfo: this request provides information if the layer is marked as 'queryable'. When this is the case the user can request data e.g. about a specific coordinate  of the map image.
* DescribeLayer: this request returns the feature types of the specified layer/layers, which can be further described using WFS or WCS requests. This request is dependent on the SLD Profile of the WMS.
* GetLegendGraphic: this request returns an image of the map's legend, providing a visual guide to the map elements.

A WMS server usually serves the map in a bitmap format, e.g. PNG, GIF or JPEG. In addition, SVG can be included.

Source: https://en.wikipedia.org/wiki/Web_Map_Service

**SLD**  
SLD is an XML schema specified by the OGC used for describing the appearance of map layers. It can be used for both the rendering of raster and vector data. A typical use of SLD is to instruct a WMS how to render a specific layer.

Source: https://en.wikipedia.org/wiki/Styled_Layer_Descriptor

**SVG**  
SVG is an XML-based vector image format for two-dimensional graphics. The SVG specification is an open standard developed by the World Wide Web Consortium (W3C) since 1999. Due to the fact that SVG images and their behavior are defined in XML text files, which means that they can be searched, indexed, scripted, and compressed. As the SVG images are XML files they can be created and edited with any text editor, but are mostly created with drawing software. Some degree of SVG rendering support is present in all major modern web browsers like Mozilla Firefox, Internet Explorer, Google Chrome, Opera, Safari, and Microsoft Edge.

Source: https://en.wikipedia.org/wiki/Scalable_Vector_Graphics

**GeoServer**  
GeoServer is a Java-based software server (built on Geotools, an open source Java GIS toolkit) that allows users to view and edit geospatial data. GeoServer uses the open standards set forth by the OGG. GeoServer offers great flexibility for map creation and data sharing.  
GeoSerever allows the user to display their spatial information to the world. Implementing the WMS standard, GeoServer can create maps in a variety of output formats. OpenLayers which is a free mapping library integrated into GeoServer is making the map generation quick and easy.  

Source: http://geoserver.org/about/
  
# Prerequisites 
The project investigates how statistical information can be displayed on a webmap using WMS. For the project dummy data is created and used for the investigation. The following data and programs are needed:
* Data about the features in the shapefile: In this case dummy data is created in MS Excel which describes the amount of users of during regular hours (normal opening hours) and irregular hours (hours that the building is closed) for different buildings at the TU Delft campus.
* The dummy data described above is imported into MathWorks Matlab (http://nl.mathworks.com/products/matlab/) where it is processed to produce e.g. bar charts with the amount of users during the regular and irregular hours for the different buildings of the TU Delft campus.
* A shapefile with the basemap is created and styled using QGIS (http://www.qgis.org/nl/site/). The centerpoint of the TU Delft campus buildings is also prepared in QGIS, this points will be later used for displaying the statistical data on the right place on the map.
* GeoServer (http://geoserver.org/) is used for creating the webmap with the statistical data about the use of the TU Delft buildings during regular and irregular hours.
  
# Different visualisations/functionalities 
The user needs to open the Matlab code for either creating the bar charts or the pie charts, depending on the statistics that the user wants to display on the map. The Matlab code starts with reading the MS Excel file with the dummy data after which the bar charts or pie charts are created and stored as SVG images in the GeoServer folder.  
The user needs to prepare the basemap and shapefiles he/she wants with e.g. QGIS. This consists of different steps:
* It is important to note that the statistical data that needs to be displayed on the map needs to be represented with a point. The user wants to have bar charts which shows the amount of users during regular and irregular hours, for this the user needs to prepare a shapefile with the center points of the buildings, this point will be used to shows the statistical information at the correct spatial location.
* The first attribute of the features in the points shapefile needs to be identical to the first column in the dummy data which is used to create the bar charts or pie charts. This will be the common column which is used to replace the points with the statistical SVG images in the webmap.
    
Now that the basemap and SVG image with the statistical data are produced the user can start GeoServer to display the resulting webmap. At the moment there are two different types of visualisations for statistical data:

* a) temporal y-mirrored bar charts (with negative y axis showing a 2nd data field). This bar charts shows for the Aula and the Library of the TU Delft the amount of users during the regular and irregular hours. 

![bar chart of use of buildings](https://github.com/OTWillems/GEO1007_OTW_IJDGG/blob/master/BarChart.PNG)

* b) statistical pie chart. This figure shows the age distribution of a few district of the municipality of Delft. The labels of the pie chart mean the following: P 00 14 JR means the percentage of people in that district with an age between 0 and 14 years. The rest of the labels need to be interpreted in the same way.

![pie chart of demographic age distribution of districts](https://github.com/OTWillems/GEO1007_OTW_IJDGG/blob/master/PieChart.PNG)

1.Functionality (user perspective)  
A short description of the purpose and functionality of your application (what does the application do, how can the user interact with it, what kind of data does it publish / show). This part should be written in a way that it is understandable for non-experts (end-users).  

# Future work

# Needs to be included:

2.Technical description  
Documentation of the application from a technical viewpoint. This part must be understandable for (other) developers and implementers, so they can develop it further and/or change it when needed.  
It depends a bit on your topic what the content of this technical description should be, but say something about all of these four categories:  
a. Software developed or used:  
•the software you developed yourself: this can be new code ('from scratch'), but also changed or extended code from existing examples. Indicate in the last case the source of the example, and what you had to change or add. - when you developed a web client: a list and short explanation of the JavaScript and html files   
•also describe any server side scripting that was needed (php ?)  
•information about software you used without having to change something in the code (complete tools or parts of software libraries). Include: url of the download page of that software, and indication of the version you used for this assignment.  
•any configuration you had to do for existing tools before they could use them for your intended purpose.  
b. (Geo)data and map layers:  
•describe the (geo)data that is published by the application: data that you had to prepare yourself and the datasets that you could use 'as is'; - for the data you had to prepare: what is the data model (table structure)?  - for the data that you had to prepare / pre-process: what are the steps in the process?  
•include when applicable in the 'Code' upload the 'create table', 'alter table', or other scripts you used in preparing your data.  
c.Standards  
Used standards for communication between client and server (WMS, WFS, SOS, other?) and for data encoding (GML, CityGML, X3D, GeoJSON, other?)  
d.Other  
Other info that is relevant to understand your application from a technical viewpoint, for example: the communication between server and client (requests, responses), refresh mechanism of the published data in case it is dynamic/real-time (tracking data, weather, etc.)  

3.Status of your application  
Is there a part of the application that does not work well (or not at all) yet?  
If so, what is the problem, and how could it be solved (by you if you had more time, or by others after you).  
