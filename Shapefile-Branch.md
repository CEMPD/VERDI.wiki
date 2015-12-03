Directory structure and VERDI source code filenames for code that references openmap. (Note Jo-Ellen was trying to remove all calls to openmap, and wanted to switch to using geotools) <br>


     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                      `-- plot
                          `-- config
                              `-- PlotConfiguration.java
            `-- com
                 `-- bbn
                      `-- openmap
                          `-- util
                              `-- DeepCopyUtil.java
            `-- gov
                `-- epa
                    `-- emvl
                        `-- GridShapefileWriter.java
     
Directory structure of VERDI source code for code that references geotools. <br>
http://www.geotools.org/ <br>

     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                      `--area
                         `--target
                            `--GridInfo.java
                            `--ProjectionInfo.java
                            `--ShapeFileTableExporter.java
                            `--Target.java
                         `--AreaFilePanel.java
                      `-- commandline
                      `-- core
                           `-- VerdiAppConfigurator.java
                           `-- VerdiApplication.java
                      `-- data
                           `-- Axes.java
                           `-- BoundingBoxer.java
                           `-- ExtendAxes.java
                      `-- formula
                      `-- gis
                          `-- AddLayerWizard.java
                          `-- AddLayerWizardModel.java
                          `-- FastTileAddLayerWizard.java
                          `-- FastTileAddLayerWizardModel.java
                          `-- FastTileEditorStep.java
                          `-- FastTileLayerEditor.java
                          `-- FastTileLayerPanel.java
                          `-- FileSelectionStep.java
                          `-- LayerEditorPanel.java
                      `-- gui
                          `--DataSetPanel.java
                          `--DomainPanel.java
                          `--VerdiListPanel.java
                      `-- parser
                      `-- plot
                          `-- anim
                             `--AnimationPanel.java
                             `--AnimationPanelContour3D.java
                          `-- color
                             `--Palette.java
                             `--PalettePanel.java
                             `--PaletteSelectionPanel.java
                          `-- config
                          `-- data
                          `-- gui
                             `--ChartTitlesPanel.java
                             `--FastTilePlot.java
                             `--MapAnnotation.java
                             `--ObsAnnotation.java
                             `--VerdiBoundaries.java
                             `--VerdiStyle.java
                          `-- io
                          `-- jfree
                          `-- probe
                          `-- types
                             `--AbstractPlot.java
                             `--AbstractTilePlot.java
                             `--Contour3D.java
                          `-- util
                             `--LegendPanel.java
                       `-- util


Investigating the code within VERDI that creates the Titles, Legend, Tick Marks, and the Plot Area<br>
Notes from 12/03/2015<br>
AbstractTilePlot.java calls LegendAxis.java <br>

     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                     `--plot
                        `--types
                            `--LegendAxis.java - builds legend <br>


toolBar.add(panel) build up time panel, animate panel - all get added into ?, <br>
which gets added to Toolbar, which is a JToolBar<br>

     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                     `--plot
                         `--gui
                            `--PlotPanel.java <br>


PlotPanel.java contains:<br>
- menu bar with File, Configure, etc <br>
- Tool Bar with Timesteps <br>

     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                     `--plot
                         `--gui
                            `--FootersPanel.java calls LegendPanel <br>


<br>
     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                     `--plot
                        `--util
                           `--LegendPanel.java - at the bottom of this is a unit test that we need to check <br>

LegendAxis - scale Axis is a LegendAxis <br>

LabelsPanel.java calls FootersPanel.java <br>
FootersPanel.java --> footer1 footer2 obs <br>
PlotPanel.java    --> menubar toolbar <br>
 

     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                     `--plot
                        `--gui
                            `--ChartTitlesPanel.java calls FillConfigurator.java <br>

ChartTitlesPanel.java contains Subtitle1 Subtitle2 <br>
VerdiTileChartPanel extends VerdiChartPanel <br>
plot.getRenderer() instance of XYBlockRenderer <br>
XYPlot plot = (XYPLOT) chart.getPlot(); <br>
XYItemRenderer <br>
XYBlockRenderer <br>

anl.verdi.plot.jfree/ChartPanel.java  (right click to zoom out, etc) <br>
plot = chart.getPlot() org.jfreechart.plot.plot <br>
dataArea = info.getPlotInfo().getDataArea() <br>

     verdi_core
       `-- src
            `-- anl
                 `-- verdi
                     `--plot
                        `--types
                           `--TilePlot.java - translation between screen space and geographic space for the tiles <br>
Rectangle2D dataArea <-- what we need to use for our data space <br>
need to keep it in geographic coordinates <br>
getScreenCoordForAxis <br>
getAxisCordforMouse <br>
createchart XYZDataset <-- how did they build it from the netCDF file? <br>
XYPlot = XYPlot(dataset, xAxis, Yaxis, renderer) <br>
chart = new JFreeChart <br>
chart.removeLegend() <-- took off JFreeChart Legend <br>
chart.setBackgroundPaint.white <br>

TilePlot calls AbstractTilePlot.java to create subTitles and to update Scale Axis <br>
JFreeChart create chart (XYZ Dataset data?) <br>
