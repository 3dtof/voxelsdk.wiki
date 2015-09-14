[Voxel::DepthCameraLibrary](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1DepthCameraLibrary.xhtml) is used to load and create factory objects from board-specific libraries. See [here](Voxel::CameraSystem#internals) for the steps done in [[Voxel::CameraSystem]] to use this class.

## Functionality
This class uses [dl library](http://tldp.org/HOWTO/Program-Library-HOWTO/dl-libraries.html) in case of Linux, and [LoadLibrary API](https://msdn.microsoft.com/en-us/library/windows/desktop/ms684175(v=vs.85).aspx) in case of Windows for dynamic loading a board-specific library.

Before loading a library, it first checks whether the ABI version of Voxel library that this board-specific library was compiled with, matches with that of the currently running Voxel library's API.

## Voxel board-specific library version
In case of Windows, the file version of board-specific library DLL is supposed to be in the format 'ABI_VERSION.0.0.0', where 'ABI_VERSION' is the ABI version of Voxel library that this board-specific library was compiled with. In case of Linux, ABI_VERSION is to be set as 'SO_VERSION' attribute in the board-specific library. See [here](Voxel Camera Developer Guide#create-shared-library) for a detailed example of how to set this version information.