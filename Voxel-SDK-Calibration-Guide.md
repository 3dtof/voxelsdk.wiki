This section of wiki deals with calibrating your depth camera so that distances shown in point cloud correspond to actual distances in the scene. It is important to realize that calibration is dependent on certain parameters of a depth camera. We call such parameters as calibration defining parameters or simply "defining parameters". So, calibration needs to be done and stored for different set of defining parameters. 

Each such calibration is clubbed with defining parameters in the form of configuration file for camera profile. See [[Configuration Files]] for format of camera profile configuration files along with examples. Note that Voxel SDK provides API to create/modify/delete camera profile configuration files as part of [[Voxel::DepthCamera]] and [[Voxel::ConfigurationFile]]. Also, [[CameraSystemConfigTest Tool]] is available to perform these operations from command line.

The companion "Voxel Viewer" software of Voxel SDK, provides a graphical step-by-step procedure to perform the complete calibration for TI's depth cameras. In what follows, we will describe the calibration in detail so that an SDK user may perform the calibration manually or using Voxel SDK directly.

# Supported Calibrations
In order to get information about what calibrations are supported by a particular depth camera, you can use SDK as follows (apart from guessing by looking at default camera profile configuration files :)). The code snippet below simply prints all the calibration information. One could in principal use this do programmatic decisions. In fact, this information is used by the companion "Voxel Viewer" to perform calibration and write camera profiles.

```c++
using namespace Voxel;
.
.
.
DepthCameraPtr depthCamera = cameraSystem.connect(device);

const Map<String, CalibrationInformation> &info = depthCamera->configFile->getCalibrationInformation();

for(auto &e: info)
{
   std::cout << std::endl << "=================" << std::endl;
   std::cout << "Calibration name = " << e.second.name << " with id = " << e.second.id << std::endl;
   
   std::cout << "Defining parameters = ";
   for(auto &d: e.second.definingParameters)
     std::cout << d << " ";
   std::cout << std::endl;

   std::cout << "Calibration parameters = ";
   for(auto &c: e.second.calibrationParameters)
     std::cout << c << " ";
   std::cout << std::endl;
}
```

# Types of Calibration
Various types of calibration to be performed typically for a TI's depth camera are listed below.

1. [[Lens Calibration]]
2. [[Frequency Calibration]]
3. [[Cross Talk Calibration]]
4. [[Non-linearity Calibration]]
5. [[Temperature Calibration]]
6. [[Common Phase Offset Calibration]]
7. [[Pixel-wise Phase Offset Calibration]]