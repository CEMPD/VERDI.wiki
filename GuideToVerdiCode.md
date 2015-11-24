

Description of VERDI and links to JavaDocs for code in VERDI:<br>
Note: VERDI uses Repast Simphony for some of the UI components:<br>
http://repast.sourceforge.net/docs/api/repast_simphony/index.html<br> 
http://repast.sourceforge.net/docs.php<br>
http://repast.sourceforge.net/docs/RepastJavaGettingStarted.pdf<br>
(One problem is that the source code for repast symphony either isn't with the code, or the eclipse debugger environment isn't set up to find it)<br>
It also supports GIS:<br>
http://repast.sourceforge.net/repast_3/how-to/Gis_How_To.html<br>
Repast Simphony may use openmap (Jo Ellen is looking to replace openmap with GeoTools<br>
http://www.isti.com/libs/OpenMap/doc/api/com/bbn/openmap/proj/coords/package-use.html<br>
http://docs.geotools.org/latest/userguide/tutorial/quickstart/eclipse.html<br>

VERDI and Geotools uses Java Advanced Imaging for raster support
(code provided with VERDI) 
http://download.java.net/media/jai/builds/release/

VERDI uses ImageIO read and write raster files (save image as jpg, etc)<br>

VERDI uses netcdf-java for reading data in I/O API CMAQ output and WRF output files<br>
http://www.unidata.ucar.edu/blogs/news/entry/netcdf-java-library-and-tds<br>
http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/tutorial/<br>

VERDI uses JFreeChart for plots other than the Fast Tile and Areal Interpolation plot<br>
http://www.jfree.org/jfreechart/

VERDI uses log4j for logging error messages<br>
https://github.com/CEMPD/VERDI/wiki/Error-or-Debugging-messages-in-VERDI<br>

We are currently using git.
A local git repository is created <br>
This directory should be in a different location than the eclipse workspace directory<br>
You will want to use git clone to get a copy of the code with all of the branches.<br>
You can then create a new branch and begin to work on changes.<br>
The code that Jo Ellen worked on to remove reading bin files and using geotools for shapefiles is under the Shapefiles Branch.<br>
More information here: <br>
https://github.com/CEMPD/VERDI/wiki/Shapefile-Branch

To see how we set up a chrome book that runs ubuntu to install eclipse and use git clone to get the code from github.<br>
https://github.com/CEMPD/VERDI/wiki/Eclipse-on-ubuntu<br>

https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell<br>


**Main Window Menu Options** - all the following options are controlled by the ([plugin.xml](https://github.com/CEMPD/VERDI/wiki/plugin.xml))

     File
       `-- Open Project
       `-- Save Project
       `-- View Script Editor
       `-- Exit
     Plots
        `-- Undock all plots
        `-- Animate Tile Plots
     Window
        `-- Datasets
        `-- Areas
        `-- Formulas
        `-- Script Editor (if View Script Editor has been activated)
        `--  List of Plots (if plots have been created)
     Help
        `--Search
        `--VERDI Help Docs
        `--About

**All Panes within VERDI can be resized, closed or externalized**<br>
using the package ([saf.core.ui.actions](https://rawgit.com/CEMPD/VERDI/master/verdi_saf_ui/doc/saf/core/ui/actions/package-summary.html))<br>

     Pane
     --Minimize this view
     --Float or Externalize View 
     --Maximize this view
     --Close this view

**Dataset Panel** is controlled by the ([DataSetPanel](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/gui/DataSetPanel.html))<br>

     Dataset Panel
     --Add local dataset
     --Remove local dataset
     --Add remote dataset
         -- Remote File Access
     --Variables List
        -- Action: Double click to add the variable as a formula

**Time Steps** are controlled by the ([TimePanel](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/gui/TimePanel.html))<br>

     Time Steps Panel
     --Use Time Range Checkbox
       --Min Spinner
       --Max Spinner

**Layers Panels**([LayerPanel](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/gui/LayerPanel.html))<br>
     
     Layers Panel
     --Use Layer Range Checkbox
        -- Min Spinner
        -- Max Spinner

**Domain Panel** ([DomainPanel](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/gui/DomainPanel.html))<br>
     
     Domain Panel
     --Edit 
     --Metadata textbox view

**Formulas Panel**([FormulaPanel](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/gui/AddFormulaPanel.html))<br>

     Formula Panel
     --Delete Formula
     --Text Box, Add
     --Display Selected Formula in upper right hand side of VERDI Plot Window

**Area Panel**([AreaFilePanel](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/area/AreaFilePanel.html))<br>
     
     Areas
     --Add Area File
        --Open Area File: File
            --Open Area File: Coordinates
                --Please select the name field
     --Delete Area File (note this doesn't seem to work)

*Adding and Removing an Area File*<br> ([VerdiApplication](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/core/VerdiApplication.html)) under: anl.verdi.core.VerdiApplication.loadAreaFile(File[])<br>
*Areas List*<br>

**Creating Plots**([PlotFactory](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/gui/PlotFactory.html))<br>

**Fast Tile Plot**([FastTilePlot](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/gui/FastTilePlot.html))<br>

     Fast Tile Plot Menu Options
     --File
        --Print
        --Export as Image
     --Configure
        --Configure Plot
        --Load Configuration
        --Save Configuration
     --Controls
        --Zoom
        --Probe
        --Set Row and Column Ranges
        --Show Gridlines
        --Show Lat/Lon
     --Plot
        --Time Series of Probed Cells (Greyed out unless Probed Region is selected)
        --Time Series Bar of Probed Cells (Greyed out unless Probe Region is selected)
        --Time Series of Min Cells
        --Time Series of Max Cells
        --Animate Plot
        --Add Overlay
      --GIS Layers
        --Add Map Layers
        --Configure GIS Layers
        --Set Current Maps as Plot Default (currently greyed out)

     Plot GUI User Actions
     --Time Step Spinner
     --Layer Spinner
     --Stats Pull-down Menu for Grid Cell Time Aggregate Statistics
     --Animation
       --Move one timestep to left
       --Move one timestep to right
       --Play/Stop
       --Text box to set animation delay in ms

     Right Click Mouse Options
       --Properties...
       --Save Image As...
       --Print...
       --Zoom_In
       --Zoom_Out
       --Max_Zoom_Out

**Areal Interpolation Plot**([FastAreaTilePlot](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/gui/FastAreaTilePlot.html))<br>

     Areal Values for Polygon Segment
     (Fixing Georeferencing capabilities in VERDI by upgrading to using GeoTools.)
     File
     (Same Pull Down Menu Option for File as Fast Tile Plot with this added:)
     --Export Areal Plot Data to Shapefiles 
     --Options
       --Show Area Averages
       --Show Area Totals (Clip between the grid and geographic boundaries, clip between two shapefiles (polygon shapefile and geographic boundary shapefile)
       --Show Gridded Data
       --Selected Areas
       --All Areas
     (Same Right Click Options as Fast Tile Plot with this added:)
     --Right Click Action on Plot
        --Area Information
           --View Area Values for the Selected Formulas
              --Save as spreadsheet

GridShapeFileWriter.java (currently commented out - as EPA was reporting that the saved Shapefile wasn't correctly geo-located over a map when they imported the shapefile written by VERDI into another GIS system.<br>

We may want to look at the following code for how to convert lat/lon on sphere to other projections, ie. Mercator<br>
http://wiki.openstreetmap.org/wiki/Mercator<br>
     (Same Plot Menu Options as Fast Tile Plot with this added:)<br>

*Vertical Cross Section Plot*<br>

     Vertical Cross Section Pop-up Menu
     --Text Box Vertical Cross Section
     --Select Cross Section
       --Toggle on/off X-Axis Cross Section
         --Select Column Spinner
       --Toggle on/off Y-Axis Cross Section
         --Select Row Spinner
     --OK or Cancel Button

*Time Series Plot*([TimeSeriesPlotRequest](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/gui/TimeSeriesPlotRequest.html))<br>

*Time Series Bar Plot*([TimeSeriesBarPlot](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/types/TimeSeriesBarPlot.html))<br>

*Scatter Plot*([ScatterPlot](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/types/ScatterPlot.html))<br>

*Contour Plot*([ContourPlot3D](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/types/Contour3D.html))<br>

**Plot Menu Bar**([PlotUtil](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/util/package-summary.html))<br>
Plot Menu Bar options all called from: anl.verdi.plot.gui.FastTilePlot.getMenuBar()<br>
*File Menu*<br>
*Print*([PlotPrintAction](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/util/PlotPrintAction.html))<br>
*Export as image*([PlotExporterAction](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/util/PlotExporterAction.html))<br>

*Configure Menu*<br>

**Configure Plot**<br>from anl.verdi.plot.gui.FastTilePlot.editChartProperties()<br>
or from other plots it is from anl.verdi.plot.types.AbstractPlot.VerdiChartPanel.doEditChartProperties()<br>
*Titles*([ChartTitlesPanel](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/gui/ChartTitlesPanel.html))<br>
**Color Map**([Color Package](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/color/package-summary.html))<br>
Still not sure what causes the Fast Tile Plot to create the Color Map tab, while the other plots omit this.<br>
Here is a java tutorial on how to create a tabbed pane.<br>
**Labels**
**Other**
([tabbedpane](http://docs.oracle.com/javase/tutorial/uiswing/components/tabbedpane.html))<br>
*Save Configuration*<br>
*Load Configuration*<br>

**Controls Menu**([FastAreaTilePlot](https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/plot/gui/FastAreaTilePlot.html))<br>
     Controls
       --Zoom
       --Probe
       --Probe at a Single Point
       --Probing a Domain Region of Data
       --Set Row and Column Ranges
       --Show Grid Lines
       --Show Latitude and Longitude
anl.verdi.plot.gui.FastTilePlot.DataRangeDialog.createMiddlePanel()<br>

**Plot Menu Options**<br>
*Time Series Plots*<br>
*Animate Plots*<br>
*Add Overlays*<br>
*Observational Data Overlays*<br>https://rawgit.com/CEMPD/VERDI/master/verdi_core/doc/anl/verdi/core/VerdiApplication.html
*Vector Overlays*<br>

**GIS Layers**<br>
*Add Map Layers*<br>
*Configure GIS Layers*<br>

**Supported Grid and Coordinate Systems  (Map Projections)**<br>

**I/O API-formatted Data**<br>
**CAMx Gridded Data**<br>

**I/O API Utilities, Data Conversion Programs,  and Libraries**<br>


**Mathematical Functions**<br>
*Unary Functions*<br>
*Binary Operators*<br>
*Boolean Operators*<br>

     VERDI Command Line Script Options
     --Look at the Java Strings API

([Strings Datatype]http://introcs.cs.princeton.edu/java/31datatype/)


**VERDI Batch Script Editor**<br>

**Specify hour/time step formula in batch script mode**<br>

**Mathematical function capability in batch script mode**<br>

**Areal Interpolation Calculations**<br>

**I/O Service Provider (IOSP) Interface for CAMx:Incorporating the IOSP into netcdf-java Library**<br>

