### Install the OpenCv Library on your OS
OpenCV - [opencv.org](https://opencv.org/) - open-source software for image processing and visualization.

## Relevant Information
- OpenCv usage on Neptus, in Linux OS, was only tested with 4.x.x versions, latest version may not work properly.
- OpenCv usage on Neptus, in Windows OS, was only tested with 4.8.0 version.

## Ubuntu, Mint, Debian

sudo apt install libopencv4.5d-jni


## Windows

### For Win 64 bits

 - Run [opencv-4.8.0-windows.exe](https://github.com/opencv/opencv/releases/download/4.8.0/opencv-4.8.0-windows.exe) and select Program Files location, to extract OpenCv. (if needed install the [Microsoft Visual C++ Redistributable package](https://aka.ms/vs/17/release/vc_redist.x64.exe)).
 - Or download from alternative location [opencv-4.8.0-windows.exe](https://www.lsts.pt/bin/opencv/v4.8.0-x64_x86/opencv-4.8.0-windows.exe) and do the same as above, select Program Files location, to extract OpenCv (if needed install the [Microsoft Visual C++ Redistributable package](https://www.lsts.pt/bin/opencv/v4.8.0-x64_x86/VC16-17_redist.x64.exe)).
 - To have support for the [SRT](https://www.haivision.com/products/srt-secure-reliable-transport/) format you need to patch (unzip on top your windows installation the following [zip path](https://www.lsts.pt/bin/opencv/v4.8.0-x64_x86/opencv-4.8.0-windows-patch_for_srt.zip) (replaces with a DLL compiled with SRT support).