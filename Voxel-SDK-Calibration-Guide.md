This section of wiki deals with calibrating your depth camera so that distances shown in point cloud correspond to actual distances in the scene. It is important to realize that calibration is dependent on certain parameters of a depth camera. We call such parameters as calibration defining parameters or simply "defining parameters". So, calibration needs to be done and stored for different set of defining parameters. 

Each such calibration is clubbed with defining parameters in the form of configuration file for camera profile. See [[Configuration Files]] for format of camera profile configuration files along with examples. Note that Voxel SDK provides API to create/modify/delete camera profile configuration files as part of [[Voxel::DepthCamera]] and [[Voxel::ConfigurationFile]]. Also, [[CameraSystemConfigTest Tool]] is available to perform these operations from command line.

The companion "Voxel Viewer" software of Voxel SDK, provides a graphical step-by-step procedure to perform the complete calibration for TI's depth cameras. In what follows, we will describe the calibration in detail so that an SDK user may perform the calibration manually or using Voxel SDK directly.

Various types of calibration to be performed for a TI's depth camera.

1. [[Lens Calibration]]
2. [[Frequency Calibration]]
3. [[Cross Talk Calibration]]
4. [[Non-linearity Calibration]]
5. [[Temperature Calibration]]
6. [[Common Phase Offset Calibration]]
7. [[Pixel-wise Phase Offset Calibration]]
