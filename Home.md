Welcome to the gams2shademap wiki!

# GAMS to Shademap

A free software interface from GAMS to Shademap developed by Uwe A. Schneider. Other GAMS interfaces can be found [here](https://www.fnu.uni-hamburg.de/outreach/tools.html). 

* [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)
* [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)
* [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)
* [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)
* [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)
* [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)
* [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps) 
* [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement)

***

Other GAMS interfaces

| [GAMS2Gnuplot](https://github.com/uwe-schneider/gnuplotxyz/wiki#gnuplotxyzgms) | [GAMS2Shademap](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)  | [GAMS2Powerpoint](https://github.com/uwe-schneider/gams2powerpoint/wiki#gams-to-powerpoint)  | [GAMS2GAMS](https://github.com/uwe-schneider/gams2gams/wiki#gams-to-gams)  | [GAMS Memory](https://github.com/uwe-schneider/gamsmemory/wiki#gams-memory-analysis-tool) |
|:-:|---|---|---|---|

***

## Description

"ShadeMap is a tool, developed by Mark Horridge, for shading or colouring regions of simple maps according to each region's score" ([ShadeMap webpage](https://www.copsmodels.com/shademap.htm)). The GAMS to ShadeMap interface passes regional scores from GAMS programs to ShadeMap. The interface is developed for a Windows Operating System.  

([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))


## Installation

1) Download Shademap program from [Mark Horridge's webpage](https://www.copsmodels.com/shademap.htm). Extract files for Shademap program ("shademap.exe","shademap.chm") to your GAMS system directory. 

2) Download [shademap.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/shademap.gms) and place in ".\inclib" subdirectory of GAMS system

3) Create a ".\gislib" subdirectory of GAMS system

4) For each map, place three files in the ".\gislib" subdirectory of GAMS system. You can create these files on your own (see description below) or download them for available maps from below:

([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))

#### Existing Maps 
* [Worldcountries](https://github.com/uwe-schneider/gams2shademap/wiki#world-countries)
* [Continents](https://github.com/uwe-schneider/gams2shademap/wiki#continents)
* [Europe](https://github.com/uwe-schneider/gams2shademap/wiki#europe)
* [Europe NUTS2](https://github.com/uwe-schneider/gams2shademap/wiki#europe-nuts2)
* [USA_States](https://github.com/uwe-schneider/gams2shademap/wiki#all-us-states)
* [USA_States_48](https://github.com/uwe-schneider/gams2shademap/wiki#the-contiguous-us-states)
* [USFASOM_10region](https://github.com/uwe-schneider/gams2shademap/wiki#10-us-fasom-regions)
* [USCounties](https://github.com/uwe-schneider/gams2shademap/wiki#us-counties)
* [GGIFasom](https://github.com/uwe-schneider/gams2shademap/wiki#ggifasom-regions)

([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))
 

## Syntax and Use

A map is invoked through the following statement in your GAMS program.

`$libinclude shademap <map ID> <Parameter>`

for example:

`Set yoursetname /<firstmapelement, ... , lastmapelement>/;`

`Parameter v(yoursetname) Shade Values for the Map of Europe;`

`v(yoursetname) = uniform(0.5,1);`

format options - see below

`v(yoursetname) = uniform(0.5,1);`

`$libinclude shademap Europe v`

`v(yoursetname) = uniform(2,3);`

`$libinclude shademap Europe v`

`map ID` must be the filename (without the extension) of the *.mif, *.mid files, which reside in the .\gislib subdirectory of GAMS system.  `yoursetname` can be more or less any name but the elements of this set must be identical with the elements of the second index in the set `<map ID>_map(<map ID>_r,*)` in the file <map ID>_sm.gms in the .\gislib subdirectory of GAMS system. 

If you create a map using the procedure below, a set called <map ID>_sm will be created in a file called <map ID>_set.gms which you could use. 

([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))

 
## Format Options 

[Colors](https://htmlpreview.github.io/?https://raw.githubusercontent.com/uwe-schneider/gamstool-screenshots/master/colorchoices.htm) 

(the values of the global variables are case sensitive. "False" may not work, but "false" does.)

`$setglobal sm_LineWidth 0`

`$setglobal sm_RegLineWidth 0`

`$setglobal sm_FontSize 6`

`$setglobal sm_SpaceAround 10`

`$setglobal sm_DesiredWidth 700`

`$setglobal sm_yytrans 120`

`$setglobal sm_xDistort 0`

`$setglobal sm_yDistort 0`

`$setglobal sm_DotCentroids false`

`$setglobal sm_DotPolyStarts false`

`$setglobal sm_UseGreys false`

`$setglobal sm_OrdinalShades false`

`$setglobal sm_RGBScores false`

`$setglobal sm_NumberRegions false`

`$setglobal sm_ShowScores false`

`$setglobal sm_ShowNames false`

`$setglobal sm_NumberRegionPatch false`

`$setglobal sm_ScoreNDec 1`

`$setglobal sm_LegendPos "10 70"`

`$setglobal sm_LowColor blue`

`$setglobal sm_MidColor red`

`$setglobal sm_HighColor mediumorchid`

`$setglobal sm_ShowLegend true`

`$setglobal sm_TitlePos "70 95"`

`$setglobal sm_Title "My Plot Title"`

`$setglobal sm_BackgroundColor orangered`

`$setglobal sm_RegLineColor yellow`

`$setglobal sm_AutoScale false`

`$setglobal sm_ScaleBounds "0 50"`

([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))

## Syntax for Loops

You can loop over shademap statements.

Outside the loop, place the following statement:

`$libinclude shademap <map ID> loop`

If you want to see the loop element in the title, put the following statement(s) below before the loop:

`$setglobal sm_loop1 MyScenarioSet1`

`$setglobal sm_loop2 MyScenarioSet2`

`$setglobal sm_loop3 MyScenarioSet3`

Inside the loop, as before place

`$libinclude shademap <map ID> <Parameter>`


for example:

`$libinclude shademap <map ID> loop`

`$setglobal sm_loop1 MyScenarioSet1`

`$setglobal sm_loop2 MyScenarioSet2`

`$setglobal sm_loop3 MyScenarioSet3`

`$setglobal sm_Title "This plot shows: "`

`LOOP( (MyScenarioSet1, MyScenarioSet2,MyScenarioSet3),`

`$libinclude shademap <map ID> <Parameter>`

`);`


([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))
 

## Map Examples

The following maps are produced by i) extracting the map files to the .\gislib subdirectory of your GAMS directory, ii) copying the program code into GAMS IDE, iii) saving the map as *.emf file. The image on this web page is a *.svg file, which was obtained from the *.emf file with Adobe Illustrator. 

### World Countries

Download [WorldCountries.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/WorldCountries.zip), [WorldCountries_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/WorldCountries_set.gms)

`$include WorldCountries_set.gms`

`Parameter v(WorldCountries_sm) Shade Values for the Map of WorldCountries;`

`v(WorldCountries_sm) = uniform(0.5,1);`

`$setglobal sm_LowColor blue`

`$setglobal sm_MidColor green`

`$setglobal sm_HighColor yellow`

`$setglobal sm_ShowLegend true`

`$setglobal sm_BackgroundColor white`

`$setglobal sm_RegLineColor yellow`

`$setglobal sm_AutoScale false`

`$setglobal sm_ScaleBounds "0.5 1"`

`$setglobal sm_LegendPos "7 57"`

`$setglobal sm_FontSize 10`

`$libinclude shademap WorldCountries v`

![WorldCountries](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/WorldCountries.svg)


### Continents

Download [Continents.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/Continents.zip), [Continents_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/Continents_set.gms), [shademap_options.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/shademap_options.gms)

`$include Continents_set.gms`

`$include shademap_options.gms`

`Parameter v(Continents_sm) Shade Values for the Map of Continents;`

`v(Continents_sm) = uniform(0.5,1);`

`$setglobal sm_LowColor   green`

`$setglobal sm_MidColor   gold`

`$setglobal sm_HighColor  brown`

`$setglobal sm_BackgroundColor white`

`$setglobal sm_LegendPos "3 58"`

`$setglobal sm_FontSize 10`

`$libinclude shademap Continents v`

![Continents](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/Continents.svg)


### Europe NUTS2

Download [nuts2.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/NUTS2.zip), [nuts2_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/Nuts2_set.gms)

`$include Nuts2_set.gms`

`Parameter v(Nuts2_sm) Shade Values for the Map of Nuts2;`

`v(Nuts2_sm) = uniform(0.5,1);`

`$libinclude shademap Nuts2 v`

![NUTS2](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/Nuts2.svg)


### Europe

Download [Europe.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/Europe.zip), [Europe_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/Europe_set.gms)

`$include Europe_set.gms`

`$include shademap_options.gms`

`Parameter v(Europe_sm) Shade Values for the Map of Europe;`

`v(Europe_sm) = uniform(0.5,1);`

`$setglobal sm_LowColor   green`

`$setglobal sm_MidColor   gold`

`$setglobal sm_HighColor  brown`

`$setglobal sm_BackgroundColor white`

`$setglobal sm_LegendPos "15 2"`

`$setglobal sm_FontSize 8`

`$libinclude shademap Europe v`

![Europe](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/Europe.svg)


### The Contiguous US States

Download [USA_States_48.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USA_States_48.zip), [USA_States_48_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USA_States_48_set.gms)

`$include USA_States_48_set.gms`

`$include shademap_options.gms`

`Parameter v(USA_States_48_sm) Shade Values for the Map of USA_States_48;`

`v(USA_States_48_sm) = uniform(0.5,1);`

`$setglobal sm_LegendPos "80 68"`

`$setglobal sm_FontSize 8`

`$libinclude shademap USA_States_48 v`

![USA_States_48](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/USA_States_48.svg)



### All US States

Download [USA_States.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USA_States.zip), [USA_States_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USA_States_set.gms)


`$include USA_States_set.gms`

`$include shademap_options.gms`

`Parameter v(USA_States_sm) Shade Values for the Map of USA_States;`

`v(USA_States_sm) = uniform(0.5,1);`

`$setglobal sm_LegendPos "15 60"`

`$setglobal sm_FontSize 10`

`$libinclude shademap USA_States v`

![USA_States](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/USA_States.svg)

### US Counties

Download [USCounties.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USCounties.zip), [USCounties_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USCounties_set.gms)

`$include USCounties_set.gms`

`$include shademap_options.gms`

`Parameter v(USCounties_sm) Shade Values for the Map of USCounties;`

`v(USCounties_sm) = uniform(0.5,1);`

`$setglobal sm_LowColor  lightseagreen`

`$setglobal sm_MidColor  limegreen`

`$setglobal sm_HighColor mediumorchid`

`$setglobal sm_ShowLegend true`

`$setglobal sm_BackgroundColor white`

`$setglobal sm_RegLineColor white`

`$setglobal sm_AutoScale false`

`$setglobal sm_ScaleBounds "0.5 1"`

`$setglobal sm_LegendPos "10 50"`

`$setglobal sm_FontSize 10`

`$libinclude shademap USCounties v`

![USCounties.svg](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/USCounties.svg)


### 10 US FASOM Regions

Download [USFASOM_10region.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USFASOM_10region.zip), [USFASOM_10region_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/USFASOM_10region_set.gms)

`$include USFASOM_10region_set.gms`

`$include shademap_options.gms`

`Parameter v(USFASOM_10region_sm) Shade Values for the Map of USFASOM_10region;`

`v(USFASOM_10region_sm) = uniform(0.5,1);`

`$setglobal sm_LowColor   green`

`$setglobal sm_MidColor   gold `

`$setglobal sm_HighColor  brown`

`$setglobal sm_BackgroundColor white`

`$setglobal sm_LegendPos "80 68"`

`$setglobal sm_FontSize 8`

`$libinclude shademap USFASOM_10region v`

![USFASOM_10region](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/USFASOM_10region.svg)


### GGIFASOM Regions

Download [ggifasom.zip](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/ggifasom.zip), [ggifasom_set.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/maps/ggifasom_set.gms)


`$include ggifasom_set.gms`

`$include shademap_options.gms`

`Parameter v(ggifasom_sm) Shade Values for the Map of ggifasom;`

`v(ggifasom_sm) = uniform(0.5,1);`

`$setglobal sm_LowColor blue`

`$setglobal sm_MidColor green`

`$setglobal sm_HighColor yellow`

`$setglobal sm_ShowLegend true`

`$setglobal sm_BackgroundColor white`

`$setglobal sm_RegLineColor white`

`$setglobal sm_LegendPos "4 57"`

`$setglobal sm_FontSize 10`

`$libinclude shademap ggifasom v`

![GGIFasom](https://github.com/uwe-schneider/gams2shademap/blob/master/maps/ggifasom.svg)


([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))

## Map creation for GIS maps   

The following steps describe how to create new maps. 

1) Get map data as shape files. Shapefiles can be obtained from GIS software applications or downloaded from the internet. Useful sites: [Administrative Areas of All Countries](https://gadm.org/), [Natural Earth Data](http://www.naturalearthdata.com/downloads/), [ESRI Open Data](https://hub.arcgis.com/pages/open-data), [USGS Earth Explorer](https://earthexplorer.usgs.gov/), [Socioeconomic Data and Applications Center](https://sedac.ciesin.columbia.edu/), [Open Topography](https://opentopography.org/), [UNEP Environmental Data Explorer](http://geodata.grid.unep.ch/), [Terra Populus](https://terra.ipums.org/)

2) Place shape files in a single zip file and save it. 

3) Convert Shape files to MIF/MID format using [Geoconverter](https://geoconverter.infs.ch/). Choose the option "Vector File to ...", attach the zip file from step 2 and choose as export format MapInfo File (MIF). Once the conversion succeeded download the results. Geoconverter produces a zip file which contains a MIF and a MID file.    

![Geoconverter](https://github.com/uwe-schneider/gamstool-screenshots/blob/master/geoconverter.png)

3) Convert Shape files to MIF/MID format using one of the following methods:

### Option A: Using Geoconverter (currently not working)
- Go to [Geoconverter](https://geoconverter.infs.ch/)
- Choose the option "Vector File to ..."
- Attach the zip file from step 2
- Select "MapInfo File (MIF)" as the export format
- Once the conversion succeeds, download the results
- Geoconverter produces a zip file containing a MIF and a MID file

![Geoconverter](https://github.com/uwe-schneider/gamstool-screenshots/blob/master/geoconverter.png)

### Option B: Using QGIS (Open Source GIS program)
- Download and install QGIS from the [official website](https://qgis.org/en/site/forusers/download.html)
- Open QGIS and start a new project
- Drag and drop your shape file into the QGIS window
- Go to "Layer" in the top menu, then select "Save As..."
- In the "Save Vector Layer as..." dialog:
  - Choose "MapInfo MIF" as the format
  - Select a destination folder and file name
  - Click "OK" to export
- The exported files will include both .mif and .mid files

4) Create a new directory of your choice and open a new GAMS project in it 

5) Rename the MIF file into `<yourmapname>_mif.gis`

   Rename the MID file into `<yourmapname>_mid.gis`

6) Create a subdirectory "gis" in your new directory (from step 4) and move or copy the two files `<yourmapname>_mif.gis` and `<yourmapname>_mid.gis` inside 

7) Save [make_GAMSshademaps.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/make_GAMSshademaps.gms) to the new directory and open a GAMS project in your new directory. 

8) Place `<yourmapname>` as set element in the set mapname. Remove all unwanted maps from set mapname.

9) If you left some of the existing map elements (e.g. gadm36_ESP_0, gadm36_ESP_1, gadm36_ESP_2, gadm36_ESP_3, gadm36_ESP_4, worldcountries) you must copy the corresponding mif/mid files for these maps from this [compressed folder](https://github.com/uwe-schneider/gams2shademap/raw/master/GIS.7z) 

10) Run [make_GAMSshademaps.gms](https://raw.githubusercontent.com/uwe-schneider/gams2shademap/master/make_GAMSshademaps.gms). This program goes through the columns of the MID file and selects the first column with unique region names. It also changes the larger MIF file into the necessary format for shademap. If all works well, the map will appear on your screen.


([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))
 
## Map enhancement

Mark Horridge has written a DOS tool to improve maps. Cleanmap.exe is included in the zip file which contains the shade map program.

Syntax: takes 2 filenames (WITHOUT extensions) and a number as parameters:

`cleanmap inmapnam outmapnam frac`
	
`inmapnam` = name of existing MapInfo region boundaries files (suffixed MIF/MID) 	

`outmapnam` = name of new MapInfo region boundaries files (suffixed MIF/MID) 	

`frac` = fraction (eg, 0.01) remove polygons area < frac*largest poly in region 	

`tol` (optional) = remove polygons area < tol. The largest polygon in a region is never removed. 	

([Home](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)    [Description](https://github.com/uwe-schneider/gams2shademap/wiki#description)    [Installation](https://github.com/uwe-schneider/gams2shademap/wiki#installation)    [Syntax and Use](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-and-use)    [Format Options](https://github.com/uwe-schneider/gams2shademap/wiki#format-options)    [Syntax for Loops](https://github.com/uwe-schneider/gams2shademap/wiki#syntax-for-loops)    [Map Examples](https://github.com/uwe-schneider/gams2shademap/wiki#map-examples)    [Map Creation](https://github.com/uwe-schneider/gams2shademap/wiki#map-creation-for-gis-maps)    [Map Enhancement](https://github.com/uwe-schneider/gams2shademap/wiki#map-enhancement))

