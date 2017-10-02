### Install the Visualization toolkit on your OS
The Visualization toolkit (Kitware) - [http://www.vtk.org/](http://www.vtk.org/) - open-source software for 3D computer graphics, image processing and visualization.

## Relevant Information
- VTK usage on Neptus was only tested with vtk 6.3 versions, latest version may not work properly.

## Ubuntu

sudo apt-get install libvtk6.3 libvtk-java

## Other distros

Download [this compressed file](???) and extract it into your Neptus folder.

## Windows
(VTK compiled using MinGW-w64)
### For Win 64 bits

 - You can install the following [VTK-6.3.0-x64-64bit.exe](???)

### Compile it yourself to install it

Operative System we used: Windows 10 x64
## Download/Install

 - Java JDK 1.8.0 build 131 (oracle.com)

 - Apache Ant v1.10.1 (ant.apache.org) |
Defined JAVA_HOME and ANT_HOME
(www.mkyong.com/ant/how-to-install-apache-ant-on-windows/) |
Define ANT_OPTS=”-Xms10m -Xmx912m”

 - CMake v3.9.1 x64 (cmake.org)
Choose “Add to system PATH” when asked during installation

 - Make v3.81 (gnuwin32.sourceforge.net)
Add “...\bin” folder to “Path” in Environment Variables

 - Win-builds v1.5.0 (win-builds.org)
Choose “x86-64”
Hit “Process”
Add “...\bin” folder to “Path” in Environment Variables
