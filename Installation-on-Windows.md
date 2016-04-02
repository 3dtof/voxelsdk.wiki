Voxel-SDK currently supports Windows 7. The binaries provided below are only for 64-bit Windows 7. However, one can compile Voxel-SDK for 32-bit Windows and get it working by following instructions given in [[Build from source on Windows]]

Voxel-SDK binaries have been built with Visual Studio 2013 (VS2013). So, all pre-requisites and any code using it must necessarily be built with VS2013.

## Prerequisites
Before Voxel-SDK can be installed on Windows, the following pre-requisites have to installed.

1. Qt5 for Windows. [Click here for Qt 5.4 (64-bit).](http://download.qt.io/official_releases/qt/5.4/5.4.2/qt-opensource-windows-x86-msvc2013_64-5.4.2.exe.mirrorlist)
2. PCL-1.7.2. [https://github.com/3dtof/pcl/releases/tag/1.7.2].

Note: Please use PCL-1.7.2-AllInOne-win64.exe for Release builds. For Debug mode, use PCL-1.7.2-AllInOne-win64-Debug.exe. Note that if you building Voxel SDK with RelWithDebInfo (Release with debug information) mode, then please use the release version of PCL and not the debug version. Please remember that if you use link with wrong version (Debug build of SDK with PCL in release mode or vice versa), SDK will throw access violation errors.

## Voxel-SDK
After the pre-requisites have been installed, download the latest "Voxel SDK-X.Y.Z-win64.exe" from [https://github.com/3dtof/voxelsdk/releases] and run it.

This would install the following components. You can choose which ones are needed in the UI of the installer.

1. Voxel-SDK libraries
2. Voxel-SDK C++ headers
3. Voxel-PCL integration
4. Voxel-PCL C++ headers
5. TI3DToF libraries and C++ headers -- This adds support for TI's ToF cameras
6. Voxel-SDK Test programs
7. Voxel-SDK Applications - Currently SimpleVoxelViewer and [[Voxel CLI]]

The installer also installs

1. Drivers for the TI ToF cameras
2. Visual Studio 2013 runtime environment