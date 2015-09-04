[Voxel::DepthCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1DepthCamera.xhtml) is the core API class which provides access to various functionality of a depth camera. This is an abstract class which is inherited further in TI3DToF library to make it specific to ToF technology [Voxel::TI::ToFCameraBase](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCameraBase.xhtml) and then to TI's chipsets via [Voxel::TI::ToFCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCamera.xhtml), [Voxel::TI::ToFHaddockCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFHaddockCamera.xhtml), [Voxel::TI::ToFTintinCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml), and [Voxel::TI::ToFCalculusCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCalculusCamera.xhtml). Even these are all abstract classes. These chipset-specific classes are then inherited in board-specific classes in separate libraries. For instance, Voxel-A board which has Haddock chipset, is supported by [Voxel::TI::Voxel14Camera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1Voxel14Camera.xhtml) inherited from [Voxel::TI::ToFHaddockCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFHaddockCamera.xhtml). See diagram below.

[![Voxel Library Architecture](http://3dtof.github.io/voxelsdk-doc/svgs/library-architecture.svg)](http://3dtof.github.io/voxelsdk-doc/svgs/library-architecture.svg)

A depth camera instance consists of two primary components:

1. [[Voxel::RegisterProgrammer]] instance which can be used to read/write specific parameter or register.
2. [[Voxel::Streamer]] instance which provides stream of raw frames from depth camera board. These frames are then processed further to get corresponding depth frames and point cloud frames.

## Data Pipeline
The data pipeline of a depth camera is as follows:

[![Voxel Data Pipeline](http://3dtof.github.io/voxelsdk-doc/svgs/data-pipeline.svg)](http://3dtof.github.io/voxelsdk-doc/svgs/data-pipeline.svg)

Please click on the above diagram to get an enlarged view where you can click on any of the boxes and texts to get API information about them.

### Frame types
In the data pipeline, there are essentially three stages of processing which takes a raw data frame captured from depth camera hardware to point cloud frame. So, in total there are four types of frames. These four frame types are represented via an 'enum' [Voxel::DepthCamera::FrameType](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1DepthCamera.xhtml#a894e0d17fd2315cf1eedc1cb60114a91).

1. **Raw (unprocessed) frame:** This is the type of frame captured from depth camera hardware as is, via a derived class of [[Voxel::Streamer]]. Typically, this frame type is [Voxel::RawDataFrame](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1RawDataFrame.xhtml).
2. **Raw (processed) frame:** This is generated after processing the raw data frame. For ToF technology in general, this is a derived class of [Voxel::ToFRawFrame](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1ToFRawFrame.xhtml), or under some conditions a derived class of [Voxel::ToFRawIQFrame](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1ToFRawIQFrame.xhtml). The former one contains phase and amplitude data, while the latter contains in-phase and quadrature components of depth information.
3. **Depth frame:** This is the depth data frame consists of depth in meters at each pixel along with amplitude information. This is represented by [Voxel::DepthFrame](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1DepthFrame.xhtml).
4. **Point cloud frame**: This is the point cloud data frame which consists of XYZI data, that 3D location with intensity (normalized) information. This is represented by [Voxel::XYZIPointCloudFrame](http://3dtof.github.io/voxelsdk-doc/group__Frm.xhtml#ga16883b9b4646b8176d070f68f320e93e) which is a derived class of abstract class [Voxel::PointCloudFrame](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1PointCloudFrame.xhtml).

### Data processing blocks in the pipeline
This data pipeline shown above is specific to TI's ToF technology. However, implementation of [[Voxel::DepthCamera]] is such that it can adapt to any other technologies or ToF technology from other vendors, because those specializations are present (or to be implemented in) in derived classes of [[Voxel::DepthCamera]]. In particular, the [Voxel::TI::ToFFrameGenerator](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFFrameGenerator.xhtml) is specific to TI's ToF technology, while [Voxel::TI:ToFDepthFrameGenerator](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFDepthFrameGenerator.xhtml) is specific to ToF technology in general, and the rest are not specific to any depth sensing technology. For those who are interested in knowing more about the data pipeline implementation, please look at [Voxel::DepthCamera::_captureLoop()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1DepthCamera.xhtml#a5f7b78a2c00ba1ff45f1f18e71ac9811).


### Filters
The three filter blocks (blue ones) shown in the diagram are implemented by derived class of [[Voxel::Filter]]. In order to add/remove filters to a depth camera' data pipeline, one can use Voxel::DepthCamera::addFilter() and Voxel::DepthCamera::removeFilter() APIs. The example below illustrates this by creating a 'MedianFilter' and adding it to depth camera for filtering processed frames. Note that addFilter() takes immediate effect even if the depth camera is streaming.

```c++
CameraSystem sys;

FilterPtr filter = sys.createFilter("Voxel::MedianFilter", Voxel::DepthCamera::FRAME_RAW_FRAME_PROCESSED);

if(!filter) // Could not find that filter?
  return;

Vector<DevicePtr> devices = sys.scan();

if(devices.size() == 0) // No devices to connect?
  return;

// Connecting to first device for this example
DepthCameraPtr depthCamera = sys.connect(devices[0]);

int filterID = depthCamera->addFilter(filter, Voxel::DepthCamera::FRAME_RAW_FRAME_PROCESSED);
// Here filterID identifies the added filter in the pipeline.

if(filterID < 0) // Invalid filter
  return;
.
.
.
// After your task is done...
// Try removing the filter. Return value false implies failure to remove it.
if(!depthCamera->removeFilter(filterID, Voxel::DepthCamera::FRAME_RAW_FRAME_PROCESSED)) 
  return;
```

In this example, we used CameraSystem's APIs to get the 'MedianFilter'. To know which filters are available, please use [Voxel::CameraSystem::getSupportedFilters()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1CameraSystem.xhtml#ab3b297a4d736fbccd1464bf3bcae60b4), and [Voxel::CameraSystem::getFilterDescription()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1CameraSystem.xhtml#aa413c6727165b5c25b277a65a43df89a) APIs. Some of the filters may have their own parameters which can controlled via [[Voxel::Filter]] APIs.

## Stream control and callbacks

### Stream save options

## Parameter handling

## Camera Configurations and Profiles
