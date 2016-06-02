# User Manual

This user manual gives a overview of the steps in running the code to generate the SVGs (for a QGIS map), and how to upload this content to Geoserver with the steps that need to be taken on the Geoserver to show the SVG on a webmap.

## Prepare the data for Matlab

The first step is to make sure all prerequisites are fulfilled before starting Matlab to create the charts:

1) License for MathWorks Matlab

2) Temporal/Statistical data about the features in the shapefile of the (web)map. For this case the following data about features in the shapefile of the (web)map are used:
* DUMMY_DATA.xlsx this file contains dummy data about the usage of the buildings of the TU Delft during regular and irregular hours. File can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG
* CBS_wijk_Delft.dbf this file contains data about the age distributions of the different districts in the municipality of Delft. File can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG/tree/master/SHP

## Run the Matlab code

There are two MatLab scripts that need to be run. One script will create y-mirrored bar charts of the usage of the TU Delft buildings during regular and irregular hours, the other script will create pie charts that show the age distributions of the districts in Delft.  
GEO1007_Creating_SVG_Figures_Loop.m is the MatLab script that creates the bar charts for the buildings of the TU Delft. The script can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG  
GEO1007_Creating_SVG_PieChart_Loop.m  is the MatLab script that creates the pie charts with the age distributions of the districts of Delft. The script can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG  
In order to run the scripts smooth the data files need to be in the same folder as the MatLab scrips. The output of the scripts will be placed in a sub folder called SVG.   

GEO1007_Creating_SVG_Figures_Loop.m  

    %% GEO1007 - Creating SVG Figures of the usage of the Buildings at the TU Delft Campus
    close all; clear all; clc;
    %-- Created by IJ.D.G. Groeneveld and O.T. Willems

    %% Import dummy data and (pre)processing of the data
    data = xlsread('DUMMY_DATA.xlsx');
    [num,txt,raw] = xlsread('DUMMY_DATA.xlsx'); dates = datenum(txt(2:183,2));
    unidatenum = unique(dates);
    for j = 1:length(dates)
        for k = 1:length(unidatenum)
            if unidatenum(k)==dates(j)
                dates(j) = k;
            end
        end
    end
    headers = txt(1,:);

    SLD = '<?xml version="1.0" encoding="UTF-8"?><StyledLayerDescriptor xmlns="http://www.opengis.net/sld" xmlns:ogc="http://www.opengis.net/ogc" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="1.1.0" xmlns:xlink="http://www.w3.org/1999/xlink" xsi:schemaLocation="http://www.opengis.net/sld http://schemas.opengis.net/sld/1.1.0/StyledLayerDescriptor.xsd" xmlns:se="http://www.opengis.net/se"><NamedLayer><se:Name>Building Statistics</se:Name><UserStyle><se:Name>Building Statistics</se:Name><se:FeatureTypeStyle>';

    bno = unique(data(:,1));
    datumxlabel = unique(txt(2:183,2));
    **% IMPORTANT use the correct formatIn depending on language of the OS
    formatIn = 'dd-m-yyyy';
    %formatIn = 'dd/m/yyyy';






`myFunction1`, `myFunction2`, `myFunction3`

    myFunction





