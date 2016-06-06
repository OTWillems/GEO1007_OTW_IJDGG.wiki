# User Manual

This user manual gives a overview of the steps in running the code to generate the SVGs (for a QGIS map), and how to upload this content to Geoserver with the steps that need to be taken on the Geoserver to show the SVG on a webmap.

The following link will download the files needed for the steps described below: [ZIP of Geoweb Project](https://github.com/OTWillems/GEO1007_OTW_IJDGG/archive/master.zip) (8.1 MB). It contains all the Matlab code and the QGIS projectfile to view our results.

## Prepare the data for Matlab

The first step is to make sure all prerequisites are fulfilled before starting Matlab to create the charts:

1) License for MathWorks Matlab

2) Temporal/Statistical data about the features in the shapefile of the (web)map. For this case the following data about features in the shapefile of the (web)map are used:
* DUMMY_DATA.xlsx this file contains dummy data about the usage of the buildings of the TU Delft during regular and irregular hours. File can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG
* CBS_wijk_Delft.dbf this file contains data about the age distributions of the different districts in the municipality of Delft. File can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG/tree/master/SHP

## Run the Matlab code

There are two MatLab scripts that need to be run. One script will create y-mirrored bar charts of the usage of the TU Delft buildings during regular and irregular hours, the other script will create pie charts that show the age distributions of the districts in Delft.  
GEO1007_Creating_SVG_Figures_Loop.m is the MatLab script that creates the bar charts for the buildings of the TU Delft. Also the SLD file for displaying the charts will be created and saved. The script can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG and is also displayed below.  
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
    % IMPORTANT use the correct formatIn depending on language of the OS
    formatIn = 'dd-m-yyyy';
    %formatIn = 'dd/m/yyyy';

    str = datenum(datumxlabel,formatIn);
    % IMPORTANT use the correct formatIn depending on language of the OS
    formatOut = 'dd-mm';
    %formatOut = 'dd/mm';
    strn = cellstr(datestr(str,formatOut,'local'));

    week = accumarray(data(:,1),dates(:,1),[],@(n){n});
    reg = accumarray(data(:,1),data(:,3),[],@(n){n});
    irreg = accumarray(data(:,1),data(:,4),[],@(n){n});

    %% Creating the SVG figures and the corresponding SLD file

    for i = transpose(bno) 
        bnodata = [week{i}, reg{i}, irreg{i}]; % make 3 dependable on for loop and run figure on bnodata
        bnostring = num2str(i);
    %% Create y-mirrored bar charts, save them as SVG and create SLD rule

    g = real([log10(bnodata(:,2)) -log10(bnodata(:,3))]);

    close all
    f = figure('Color','none');
    set(f,'Visible','off');
    ax1 = subplot(2,1,1,'XTickLabel',[]);
    bar(bnodata(:,1),g.*(g>0),'stacked','g')
    gt = num2str(10.^(g(:,1)));
    text(1:length(g),g(:,1),num2str(10.^(g(:,1))),'VerticalAlignment','bottom','HorizontalAlignment','center','fontsize',8)
    ylim(ax1, [0 log10(10000)]);
    ax1.YTick = [0 1 2 3 4 5];
    ax1.YTickLabel = {'0','10^{1}','10^{2}','10^{3}','10^{4}'};
    title(['Usage of building ' bnostring])
    ylabel('# Users regular hours')
    set(gca,'Color','none');

    %--
    ax2 = subplot(2,1,2,'XTickLabel',[]);
    bar(bnodata(:,1),g.*(g<0),'stacked','y')
    labels = arrayfun(@num2str,(10.^(abs(real(g(:,2))))),'uniform',false);
    htext = text(1:length(g),g(:,2),labels);
    set(htext, 'VerticalAlignment','top','HorizontalAlignment','center','fontsize',8);
    ylim(ax2,[-log10(10000) 0]);
    ax2.YTick = [-4 -3 -2 -1 0];
    ax2.YTickLabel = {'10^{4}','10^{3}','10^{2}','10^{1}',''};
    ylabel('# Users irregular hours')
    xlabel('Date')
    lim1 = get(ax1,'YLim');
    lim2 = get(ax2,'YLim');
    pos = get(ax2,'position');
    maxh = 1-2*pos(2);
    posh = maxh*sum(abs(lim2))/sum(abs(lim1)+abs(lim2));
    set(ax2,'position',[pos(1:3) posh])
    set(ax1,'position',[pos(1) pos(2)+posh pos(3) maxh-posh])

    %-- Set the x-axis labels
    ax2.XTick = [transpose(dates(1:7))];
    labels = [strn(1);strn(2);strn(3);strn(4);strn(5);strn(6);strn(7)];
    ax2.XTickLabel = labels;
    set(gca,'Color','none');

    %% Save figures as SVG
    saveas(f, ['SVG\chart_' bnostring], 'svg');

    %% SLD rule
    size = 70;
    rule = strcat('<se:Rule><se:Name>',int2str(i),'</se:Name><se:Description><se:Title>',int2str(i),'</se:Title></se:Description><ogc:Filter xmlns:ogc="http://www.opengis.net/ogc"><ogc:PropertyIsEqualTo><ogc:PropertyName>',headers(1),'</ogc:PropertyName><ogc:Literal>',int2str(i),'</ogc:Literal></ogc:PropertyIsEqualTo></ogc:Filter><se:PointSymbolizer uom="http://www.opengeospatial.org/se/units/metre"><se:Graphic><se:ExternalGraphic><se:OnlineResource xlink:type="simple" xlink:href="./SVG/chart_',int2str(i),'.svg"/><se:Format>image/svg+xml</se:Format></se:ExternalGraphic><se:Size>',int2str(size),'</se:Size></se:Graphic></se:PointSymbolizer></se:Rule>');
    SLD = strcat(SLD,rule);

    end

    SLD = strcat(SLD,'</se:FeatureTypeStyle></UserStyle></NamedLayer></StyledLayerDescriptor>');
    fid = fopen('test.sld','wt');
    fprintf(fid,'%s',SLD{1});
    fclose(fid);

GEO1007_Creating_SVG_PieChart_Loop.m

    %% GEO1007 - Creating SVG Figures of the usage of the Buildings at the TU Delft Campus
    close all; clear all; clc;
    %-- Created by IJ.D.G. Groeneveld and O.T. Willems

    %% Import dummy data
    shape = struct2table(shaperead('SHP\CBS_wijk_Delft.dbf'));

    %% SLD xml start
    SLD = '<?xml version="1.0" encoding="UTF-8"?><StyledLayerDescriptor xmlns="http://www.opengis.net/sld" xmlns:ogc="http://www.opengis.net/ogc" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="1.1.0" xmlns:xlink="http://www.w3.org/1999/xlink" xsi:schemaLocation="http://www.opengis.net/sld http://schemas.opengis.net/sld/1.1.0/StyledLayerDescriptor.xsd" xmlns:se="http://www.opengis.net/se"><NamedLayer><se:Name>Building Statistics</se:Name><UserStyle><se:Name>Building Statistics</se:Name><se:FeatureTypeStyle>';

    %% Loop over the data
    for i = 1:length(table2array(shape(:,1)));
        wkcode = char(table2array(shape(i,5)));
        if table2array(shape(i,16)) > 0
            wkname = table2array(shape(i,6));
            data = [table2array(shape(i,16)) table2array(shape(i,17)) table2array(shape(i,18)) table2array(shape(i,19)) table2array(shape(i,20))];
            variables = shape.Properties.VariableNames;
            labelst = strrep(variables(16:20),'_',' ');
            explode = ones(1,length(labelst));
            labels = strcat(transpose(labelst),': ',int2str(transpose(data)),'%');
        
            fig = figure('Color', 'white');
            set(fig,'Visible','off');
            h = pie(data, explode);%,labels);
            oldExtents = cell2mat(get(findobj(h,'Type','text'),'Extent')); % numeric array
        
            fig = figure('Color', 'none');
            set(fig,'Visible','off');
            h = pie(data, labels);%explode, labels);
            title(wkname);
            titlepos = get(gca,'Title');
            set(titlepos,'Position',get(titlepos,'Position') - [0 -0.1 0]);
        
            hText = findobj(h,'Type','text');
            newExtents = cell2mat(get(hText,'Extent')); % numeric array
            width_change = newExtents(:,3)-oldExtents(:,3);
            signValues = sign(oldExtents(:,1));
            offset = signValues.*(width_change/2);
            textPositions = cell2mat(get(hText,{'Position'})); % numeric array
            textPositions(:,1) = textPositions(:,1) + offset; % add offset
            for j = 1:length(hText) 
                hText(j).Position = textPositions(j,:);
            end
        
            saveas(fig, ['SVG\chart_' wkcode], 'svg');
            size = 60;
            rule = strcat('<se:Rule><se:Name>',wkcode,'</se:Name><se:Description><se:Title>',wkcode,'</se:Title></se:Description><ogc:Filter xmlns:ogc="http://www.opengis.net/ogc"><ogc:PropertyIsEqualTo><ogc:PropertyName>',variables(5),'</ogc:PropertyName><ogc:Literal>',wkcode,'</ogc:Literal></ogc:PropertyIsEqualTo></ogc:Filter><se:PointSymbolizer uom="http://www.opengeospatial.org/se/units/metre"><se:Graphic><se:ExternalGraphic><se:OnlineResource xlink:type="simple" xlink:href="./SVG/chart_',wkcode,'.svg"/><se:Format>image/svg+xml</se:Format></se:ExternalGraphic><se:Size>',int2str(size),'</se:Size></se:Graphic></se:PointSymbolizer></se:Rule>');
            SLD = strcat(SLD,rule);
        else
            fig = figure('Color', 'b');
            set(fig,'Visible','off');
            saveas(fig, ['SVG\chart_' wkcode], 'svg');
        end
    end

    %% Finalize SLD
    SLD = strcat(SLD,'</se:FeatureTypeStyle></UserStyle></NamedLayer></StyledLayerDescriptor>');
    fid = fopen('CBS_Pie.sld','wt');
    fprintf(fid,'%s',char(SLD(1)));
    fclose(fid);

The resulting SVG figures from the two Matlab scripts can also be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG/tree/master/SVG  
The resulting SLD file from the two MatLab scripts can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG (For the bar charts: test.sld and for the pie charts: CBS_Pie.sld)

## Prepare the shapefiles in QGIS

The shapefile that are used as basemap are downloaded from the TOP10NL and clipped to the extents of the municipality of Delft. The following layers are used: 
* CBS_delft: this file contains the outline of the municipality of Delft.
* CBS_wijk_Delft: this file contains the outlines of the districts in the municipality of Delft.
* CBS_wijk_Delft_centroid: this file is contains the centroids of the districts of the municipality of Delft. This file is created using the calculate centroid function of QGIS applied to the file CBS_wijk_Delft.
* DUMMY_shapefile_RD: this file contains the centroids of the buildings of the TU Delft. This file is created by the TRACK-id group of the GEO1101 Synthesis Project 2015-2016 of the TU Delft.
* TOP10NL_delft_gebouw: this file contains the outlines of all the buildings in the municipality of Delft.
* TOP10N_delft_gebouw_TUD: this file contains the outlines of the buildings of the TU Delft.
* TOP10NL_delft_terrein: this file contains the landuse in the municipality of Delft.
* TOP10NL_delft_water: this file contains the outlines of all the water bodies in the municipality of Delft.
* TOP10NL_delft_weg: this file contains all the roads in the municipality of Delft.
  
All these files can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG/tree/master/SHP

The next step in QGIS is to style all the layers to the wishes of the user. After this the layers styles are saved as SLD file with the save as SLD function of QGIS as can be seen in the figure below. This procedure is done for all the shape files except for the files with the centroids of the respectively the TU Delft buildings and the districts of the municipality of Delft.  
The SLD files for all the data layers can be found at: https://github.com/OTWillems/GEO1007_OTW_IJDGG/tree/master/SLD

![Save the style of the files as SLD file](https://github.com/OTWillems/GEO1007_OTW_IJDGG/blob/master/Save_SLD.PNG)

## GeoServer

Set up GeoServer following the guide that can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG/blob/master/Documentation%20GeoServer/Geoweb2016_Assignment_1.pdf

Now the user needs to add all the previous created layers and styles to the GeoServer. After which the user needs to make a group to which the layers need to be added. For ease there is already a folder called GEOWEB which can be found here: https://github.com/OTWillems/GEO1007_OTW_IJDGG when the user copies this folder to the following path all settings are at once correct in GeoServer. Path = apache-tomcat-8.0.33\webapps\geoserver\data\workspaces\GEOWEB

Due to the fact that there are at the moment two different types of charts, the charts need to be separately added to the group in order to be visible at the webmap. This is displayed in the figure below. The layer GEOWEB:CBS_wijk_Delft_centroid which shows the pie charts with the age distribution in the districts of the municipality of Delft is added (position 8). Or the user could choose to add the layer DUMMY_shapefile_RD which shows the amount of user of the TU Delft buildings during regular and irregular hours. Now the user can view the data using the OpenLayers.

![](https://github.com/OTWillems/GEO1007_OTW_IJDGG/blob/master/Add_Pie_chart.PNG)
