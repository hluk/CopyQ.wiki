# Hints: 
* **The official Build of CopyQ is done with QT 4.8**
* This manual is based on Windows XP PRO SP3 x86
* If want to see console logs you have to redirect stdout and stderr with appending ```1> logfile 2>&1```
e.g. ```copyq.exe 1> server.log 2>&1```

# Download and install QT 5.2.0
* [Qt 5.2.0 for Windows 32-bit (MinGW 4.8, OpenGL, 689 MB)](http://download.qt-project.org/official_releases/qt/5.2/5.2.0/qt-windows-opensource-5.2.0-mingw48_opengl-x86-offline.exe)
* After the standard installation append the following line to your system PATH:
```
C:\Qt\Qt5.2.0\Tools\mingw48_32\bin;C:\Qt\Qt5.2.0\Tools\mingw48_32\lib;C:\Qt\Qt5.2.0\5.2.0\mingw48_32\bin;
```

# Download and install CMake 2.8.12.2
* [CMake 2.8.12.2 Windows (Win32 Installer)](http://www.cmake.org/files/v2.8/cmake-2.8.12.2-win32-x86.exe)
* Select the option ```Add CMake to the system PATH for all users``` during the installation

# Build CopyQ
1. clone the repository: ```git clone https://github.com/hluk/CopyQ.git```
1. change into the local copy of the repository: ```cd CopyQ```
1. create a new folder e.g. **build** and change into this directory: ```mkdir build && cd build```
1. generate the MinGW Makefiles in the **build** directory: ```cmake -DWITH_QT5=TRUE -G "MinGW Makefiles" ..```
    
    If you want to build with tests (https://github.com/hluk/CopyQ/wiki/Running-Tests) and debug use: ```cmake -DWITH_QT5=TRUE -DCMAKE_BUILD_TYPE=Debug -DWITH_TESTS=TRUE -G "MinGW Makefiles" ..```

1. build CopyQ in the **build** directory: ```mingw32-make```

That's it!

# Dependencies
If you would like to use the CopyQ build on another Windows without QT installation you have to copy some files from QT into the CopyQ directory:

My CopyQ directory looks like this:
```
|   copyq.com
|   copyq.exe
|   icudt51.dll
|   icuin51.dll
|   icuuc51.dll
|   libEGL.dll
|   libgcc_s_dw2-1.dll
|   libGLESv2.dll
|   libstdc++-6.dll
|   libwinpthread-1.dll
|   msvcp100.dll
|   msvcr100.dll
|   Qt5Core.dll
|   Qt5Gui.dll
|   Qt5Network.dll
|   Qt5Script.dll
|   Qt5Svg.dll
|   Qt5Widgets.dll
|   
+---imageformats
|       qgif.dll
|       qico.dll
|       qjpeg.dll
|       qmng.dll
|       qsvg.dll
|       qtga.dll
|       qtiff.dll
|       
+---platforms
|       qminimal.dll
|       qoffscreen.dll
|       qwindows.dll
|       
+---plugins
|       libitemdata.dll
|       libitemencrypted.dll
|       libitemfakevim.dll
|       libitemimage.dll
|       libitemnotes.dll
|       libitemsync.dll
|       libitemtext.dll
|       libitemweb.dll
|       
\---themes
        dark.ini
        forest.ini
        paper.ini
        simple.ini
        solarized-dark.ini
        solarized-light.ini
        wine.ini
```

# Obsolete

### Fixed with commit [048cb15e765b6b016fbc65ad0dc3ad45e4eb2ae4](https://github.com/hluk/CopyQ/commit/048cb15e765b6b016fbc65ad0dc3ad45e4eb2ae4)
If you get this error during the build:
```
C:\temp\CopyQ\src\platform\win\winplatform.cpp: In member function 'virtual PlatformWindowPtr WinPlatform::getWindow(WId)':
C:\temp\CopyQ\src\platform\win\winplatform.cpp:97:42: error: invalid static_cast from type 'WId {aka unsigned int}' to type 'HWND'
     HWND window = static_cast<HWND>(winId);
                                          ^
src\CMakeFiles\copyq.dir\build.make:1407: recipe for target 'src/CMakeFiles/copyq.dir/platform/win/winplatform.cpp.obj' failed
mingw32-make[2]: *** [src/CMakeFiles/copyq.dir/platform/win/winplatform.cpp.obj] Error 1
CMakeFiles\Makefile2:81: recipe for target 'src/CMakeFiles/copyq.dir/all' failed
mingw32-make[1]: *** [src/CMakeFiles/copyq.dir/all] Error 2
makefile:115: recipe for target 'all' failed
mingw32-make: *** [all] Error 2
```
change the line:
```
HWND window = static_cast<HWND>(winId);
```
to this line and start again ```mingw32-make```:
```
HWND window = (HWND) winId;
```
[Thread on SO](http://stackoverflow.com/questions/14048565/get-hwnd-on-windows-with-qt5-from-wid)
