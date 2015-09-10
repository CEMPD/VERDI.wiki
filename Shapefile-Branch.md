When you try to run the Shapefile Branch code within Eclipse using the Run As: on a script under Bootstrap, I am getting the following error:
just did corePlugin.getClass: class saf.core.runtime.corePlugin
Method aMethod for class [Ljava.lang.String;
aMethod: public void saf.core.runtime.CorePlugin.run(java.lang.String[])
aMethod = public void saf.core.runtime.CorePlugin.run(java.lang.String[])
ready to aMethod.invoke, args = [Ljava.lang.string;@ldbc4a5
args = [LJava.lang.String;@ldbc4a5
in saf.core.runtime.CorePlugin.run
back from loadAppPlugin
back from LoadUIPlug
into 
caught an InvocationTargetException in Boot.run; printing get.Clause()
java.lang.IncompatibleClassChange.Error: Implementing class, java.lang.reflect.InvocationTargetException
Implementing class

Then VERDI hangs

Then 