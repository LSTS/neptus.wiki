### Install Java Development Kit
In order to run Neptus, first you need to install a Java version 1.7 run time environment (JRE). Moreover, if you want to  extend Neptus, you need to have a Java Development Kit (JDK) so that you can compile and package your code into a jar plug-in. So _download the latest Java JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)_.

### Install the Eclipse IDE
After installing the JDK, you should _install the latest Eclipse IDE (Kepler at the time of writing) from [here](http://www.eclipse.org/downloads/)_.

### Clone Neptus' Git repository into your machine
If you have Eclipse Kepler or later, you can import a project from Git. Select import from _URI_ and paste the following text into the URI: **https://github.com/LSTS/neptus.git**.
You can hit _Next_ and import the single project in that repository (Neptus).

### Run Neptus in Development mode
After cloning the Neptus repository, if all went well, a new project should be added to Eclipse's Package Explorer. Open this project and select the class _pt.up.fe.dceg.neptus.loader.NeptusMain_. Right-click it and choose _Run As..._-->_Java Application_. Neptus should start using your developing environment.