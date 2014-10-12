Nebula is written in C++ and has three dependencies:
 1. **Qt** (version 5.0 or higher) - graphical user interface
 2. **OpenGL** (version 4.0 or higher) - rendering of vector graphics
 3. **OpenCL** (version 1.1 or higher) - parallel computing. 


Additionally, the program requires an OpenCL capable graphics card.
If the above dependencies are met, it should be fairly straightforward to build and run Nebula. You would only need to install a version of Qt that includes OpenGL and make sure you have the latest driver for your graphics card. OpenCL is dynamically loaded at runtime using QLibrary.  

![Nebula](https://googledrive.com/host/0B1Q5RR8dIR7lN0dLTkVKVDVGMFU/screenshot_2014_04_05_14_00_25.jpg)
