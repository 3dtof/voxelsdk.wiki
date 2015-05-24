Voxel-SDK currently supports Windows 7. The binaries provided below are only for 64-bit Windows 7. However, one can compile Voxel-SDK for 32-bit Windows and get it working by following instructions given in [[Build from source on Windows]]

Voxel-SDK binaries have been built with Visual Studio 2013 (VS2013). So, all pre-requisites and any code using it must necessarily be built with VS2013.

## Prerequisites
Before Voxel-SDK can be installed on Windows, the following pre-requisites have to installed.

1. Qt5 for Windows.
2. PCL-1.7.2.

All prerequisites can be downloaded from [https://app.box.com/files/0/f/3013483799/Dependencies]. Qt5 installer has been split into 4 files. Please download hjsplit.exe from the same link to join those 4 files to get the full installer.

Please DO NOT install PCL-1.7.2-AllInOne-win64-Debug.exe. Use PCL-1.7.2-AllInOne-win64.exe instead. The Debug installer is only necessary if you build Voxel-SDK from source in Debug mode.

## Voxel-SDK
After pre-requisites have been installed, download the latest "Voxel SDK-X.Y.Z-win64.exe" from [https://app.box.com/files/0/f/2935158063/Windows] and run it.

This would install the following components. You can choose which ones are needed in the UI of the installer.

1. Voxel-SDK libraries
2. Voxel-SDK C++ headers
3. Voxel-PCL integration
4. Voxel-PCL C++ headers
5. TI3DToF libraries and C++ headers -- This adds support for TI's ToF cameras (currently Voxel-14 only)
6. Voxel-SDK Test programs
7. Voxel-SDK Applications - Currently SimpleVoxelViewer and [[Voxel CLI]]

The installer also installs

1. Drivers for Voxel-14
2. Visual Studio 2013 runtime environment
