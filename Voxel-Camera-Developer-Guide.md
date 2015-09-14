In order to add support for a depth-camera to work with Voxel SDK, broadly, the following steps need to be done:

1. Create a non-abstract depth-camera handling class inheriting from [Voxel::DepthCamera] or one of its child classes. If you are using TI's depth-camera chipsets, then inheriting from one of [Voxel::TI::ToFHaddockCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFHaddockCamera.xhtml), [Voxel::TI::ToFTintinCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml), and [Voxel::TI::ToFCalculusCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCalculusCamera.xhtml) as per chipset that you are using, is a natural choice.
2. Create a non-abstract camera factory class inheriting from [Voxel::DepthCameraFactory] or one of its child classes.
3. Create [Configuration Files], that is, main configuration file and at least one camera profile configuration file.
4. Create necessary device drivers for Windows and Linux platforms.
5. Create shared library (.dll/.so) with the above two classes, and link it to Voxel library and TI3DToF library as necessary.

Each of the above steps are discussed in detail below. We will use 'Tintin CDK' platform as a example here to describe the steps. The complete example can be obtained from [here](https://github.com/3dtof/voxelsdk-examples/tree/master/TintinCDK).

== A non-abstract child class of Voxel::DepthCamera ==
As mentioned above, if you are using a TI chipset, then inheriting from one its chipset specific classes - [Voxel::TI::ToFHaddockCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFHaddockCamera.xhtml), [Voxel::TI::ToFTintinCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml), and [Voxel::TI::ToFCalculusCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCalculusCamera.xhtml) is the way to go here. However, if you are using any other depth camera which uses [ToF technology](https://en.wikipedia.org/wiki/Time-of-flight_camera), you can inherit directly from [Voxel::TI::ToFCameraBase](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCameraBase.xhtml). If your depth camera does not use ToF technology, then you can inherit directly from [Voxel::DepthCamera].

Taking the example, of 'Tintin CDK', we now create a class TintinCDKCamera inheriting from [Voxel::TI::ToFTintinCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml).
```c++
class TintinCDKCamera: public ToFTintinCamera
```
