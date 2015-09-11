Directory structure and VERDI source code filenames for code that references openmap. (Note Jo-Ellen was trying to remove all calls to openmap, and wanted to switch to using geotools) <br>
http://www.geotools.org/ <br>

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
--java.lang.IncompatibleClassChange.Error
--
--When you try to run the Shapefile Branch code within Eclipse using the Run As:<br> 
on a script under Bootstrap, I am getting the following error along with some print statements from the code<br>
--just did corePlugin.getClass: class saf.core.runtime.corePlugin<br>
--Method aMethod for class [Ljava.lang.String;<br>
--aMethod: public void saf.core.runtime.CorePlugin.run(java.lang.String[])<br>
--aMethod = public void saf.core.runtime.CorePlugin.run(java.lang.String[])<br>
--ready to aMethod.invoke, args = [Ljava.lang.string;@ldbc4a5<br>
--args = [LJava.lang.String;@ldbc4a5<br>
--in saf.core.runtime.CorePlugin.run<br>
--back from loadAppPlugin<br>
--back from LoadUIPlug<br>
--into <br>
--caught an InvocationTargetException in Boot.run; printing get.Clause()<br>
--java.lang.IncompatibleClassChange.Error: Implementing class, java.lang.reflect.InvocationTargetException<br>
--Implementing class<br>
--
--Output from the debugger:
--
-Event Details
-Exception Stack trace
-org.eclipse.core.runtime.AssertionFailedException null argument

verdi_script_12km_obs_test [Java Application]	
	saf.core.runtime.Boot at localhost:45198	
		Thread [main] (Suspended (exception IncompatibleClassChangeError))	IncompatibleClassChangeError
			owns: NamedIdentifier  (id=3440)	
			Launcher$AppClassLoader(ClassLoader).loadClass(String, boolean) line: 437	
			Launcher$AppClassLoader.loadClass(String, boolean) line: 308	
			Launcher$AppClassLoader(ClassLoader).loadClass(String) line: 358	
			NamedIdentifier.getName(Citation, CharSequence) line: 475	
			NamedIdentifier.getName() line: 465	
			NamedIdentifier.toString() line: 679	
			DefaultEllipsoid(AbstractIdentifiedObject).<init>(Map<String,?>, Map<String,Object>, String[]) line: 530	
			DefaultEllipsoid(AbstractIdentifiedObject).<init>(Map<String,?>) line: 296	
			DefaultEllipsoid.<init>(Map<String,?>, double, double, double, boolean, Unit<Length>) line: 177	
			DefaultEllipsoid.createFlattenedSphere(Map<String,?>, double, double, Unit<Length>) line: 268	
			DefaultEllipsoid.createFlattenedSphere(String, double, double, Unit<Length>) line: 244	
			DefaultEllipsoid.<clinit>() line: 68	
			PGISCanvas.<init>(MapContent) line: 65	
			PiccoloMapPanel.init() line: 43	
			PiccoloMapPanel.<init>(MapContent) line: 39	
			DomainPanel.initComponents() line: 703	
			DomainPanel.<init>(MapContent) line: 133	
			DomainPanel.<init>() line: 120	
			FormulasPanel.initComponents() line: 186	
			FormulasPanel.<init>(FormulaListModel) line: 46	
			VerdiAppConfigurator.createLayout(DockingManager) line: 116	
			GUICreatorDelegate.createDisplay(IAppConfigurator, Workspace) line: 151	
			GUICreator.createDisplay(IAppConfigurator, Workspace) line: 23	
			VerdiPlugin.run(String[]) line: 116	
			CorePlugin.runApplicationRunnable(String[]) line: 87	
			CorePlugin.run(String[]) line: 38	
			NativeMethodAccessorImpl.invoke0(Method, Object, Object[]) line: not available [native method]	
			NativeMethodAccessorImpl.invoke(Object, Object[]) line: 57	
			DelegatingMethodAccessorImpl.invoke(Object, Object[]) line: 43	
			Method.invoke(Object, Object...) line: 606	
			Boot.run(PluginManager, String[]) line: 149	
			Boot.main(String[]) line: 321	
		Daemon Thread [Timer-0] (Running)	
		Thread [AWT-EventQueue-0] (Running)	
	/usr/lib/jvm/java-7-openjdk-armhf/bin/java (Sep 10, 2015 1:59:10 PM)	
--
--When you try to run VERDI 1.6 outside of eclipse using the ant build version then you get a different error.<br>
Exception in thread "main" lava.lang.NoClassDefFoundError: org/apache/log4j/Priority <br>
at simphony.util.messages.MessageCenter.getMessageCenter (MessageCenter.java:66)<br>