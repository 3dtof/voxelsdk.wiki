Voxel SDK has an extensible multi-library architecture with two core libraries and several support libraries. The two core libraries are
1. Voxel library (voxel.dll on Windows, libvoxel.so on Linux)
2. TI3DToF library (ti3dtof.dll on Windows, libti3dtof.so on Linux)

Typically, these two libraries are expected to be available in some path which is part of 'PATH' environment variable on Windows, and 'LD_LIBRARY_PATH' or standard path of /usr/lib on Linux.

[![Voxel Library Architecture](http://3dtof.github.io/voxelsdk-doc/svgs/library-architecture.svg)](http://3dtof.github.io/voxelsdk-doc/svgs/library-architecture.svg)

## Voxel Library
Voxel library is the main library to which an application program links to. All the remaining libraries are internally loaded by this library and used based on requirement. So, to an application developer, only the API of Voxel library is exposed.

Voxel library is not specific to depth camera chipsets of Texas Instruments, Inc (TI). It has been designed with extensibility in mind, to accommodate different varieties of depth camera chipsets that are coming up.

## TI3DToF Library
TI3DToF library is specific to chipsets of TI. This is not exposed to application developer, but it is used by developers who wish to create board-specific libraries supporting their hardware boards with chipsets of TI. This library does not contain any board-specific classes or structures, but rather it contains logic for handling different chipsets of TI.

## Voxel Support Libraries
Voxel support libraries are usually board specific. They expose one or more APIs which provide factory class instances to create board-specific depth cameras and/or [filters](http://3dtof.github.io/voxelsdk-doc/group__Flt.xhtml) and/or [downloaders/programmers](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1Downloader.xhtml).