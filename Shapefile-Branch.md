verdi_script_12km_obs_test [Java Application]	
	saf.core.runtime.Boot at localhost:45198	
		Thread [main] (Suspended (exception IncompatibleClassChangeError))	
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
