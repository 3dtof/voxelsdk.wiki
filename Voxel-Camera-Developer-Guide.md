In order to add support for a depth-camera to work with Voxel SDK, broadly, the following steps need to be done:

1. Create a non-abstract depth-camera handling class inheriting from [[Voxel::DepthCamera]] or one of its child classes. If you are using TI's depth-camera chipsets, then inheriting from one of [Voxel::TI::ToFHaddockCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFHaddockCamera.xhtml), [Voxel::TI::ToFTintinCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml), and [Voxel::TI::ToFCalculusCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCalculusCamera.xhtml) as per chipset that you are using, is a natural choice.
2. Create a non-abstract camera factory class inheriting from [[Voxel::DepthCameraFactory]] or one of its child classes.
3. Create [[Configuration Files]], that is, main configuration file and at least one camera profile configuration file.
4. Create necessary device drivers for Windows and Linux platforms.
5. Create shared library (.dll/.so) with the above two classes, and link it to Voxel library and TI3DToF library as necessary.

Each of the above steps are discussed in detail below. We will use 'Tintin CDK' platform as a example here to describe the steps. The complete example can be obtained from [here](https://github.com/3dtof/voxelsdk-examples/tree/master/TintinCDK).

## A non-abstract child class of [[Voxel::DepthCamera]]
As mentioned above, if you are using a TI chipset, then inheriting from one its chipset specific classes - [Voxel::TI::ToFHaddockCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFHaddockCamera.xhtml), [Voxel::TI::ToFTintinCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml), and [Voxel::TI::ToFCalculusCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCalculusCamera.xhtml) is the way to go here. However, if you are using any other depth camera which uses [ToF technology](https://en.wikipedia.org/wiki/Time-of-flight_camera), you can inherit directly from [Voxel::TI::ToFCameraBase](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCameraBase.xhtml). If your depth camera does not use ToF technology, then you can inherit directly from [[Voxel::DepthCamera]].

Taking the example, of 'Tintin CDK', we now create a class TintinCDKCamera inheriting from [Voxel::TI::ToFTintinCamera](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml).
```c++
class TintinCDKCamera: public ToFTintinCamera
```

### Create objects of [[Voxel::Streamer]], [[Voxel::RegisterProgrammer]], [[Voxel::Downloader]]
Every depth camera must necessarily have an object of [[Voxel::Streamer]] and [[Voxel::RegisterProgrammer]]. The former one, for capture of raw data frames and also stream control. The latter one, for parametric control of depth camera. Optionally, if the depth camera requires a firmware to be downloaded for it to run then an object of [[Voxel::Downloader]] would be needed.

Taking the case of 'Tintin CDK', in its depth camera's constructor, we do the following:
```c++
TintinCDKCamera::TintinCDKCamera(Voxel::DevicePtr device): ToFTintinCamera("TintinCDKCamera", device)
{
  _init();
}
```
Here we assign a string name "TintinCDKCamera" which is passed to the parent class. Note that this name should match with main configuration file's name. The _init() function is as follows:
```c++
bool TintinCDKCamera::_init()
{

  /// 1. First task is to set up the board and create Streamer and RegisterProgrammer instances
  USBDevice &d = (USBDevice &)*_device;
  
  DevicePtr controlDevice = _device;
  
  if (d.productID() == TINTIN_CDK_PRODUCT_UVC) 
  {
    _programmer = Ptr<RegisterProgrammer>(new VoxelXUProgrammer(
      { {0x2D, 1}, {0x52, 1}, {0x54, 1}, {0x4B, 2}, {0x4E, 2}, {0x58, 3}, {0x5C, 3} },
      controlDevice));
    _streamer = Ptr<Streamer>(new UVCStreamer(controlDevice));
    
    _boardRevision[0] = _boardRevision[1] = 0;
  } 
  else 
  {
    USBIOPtr usbIO(new USBIO(controlDevice));

    _programmer = Ptr<RegisterProgrammer>(new VoxelUSBProgrammer(
      { {0x2D, 1}, {0x52, 1}, {0x54, 1}, {0x4B, 2}, {0x4E, 2}, {0x58, 3}, {0x5C, 3} },
      {
        {0x58, {0x08, 0x09, 0}},
        {0x5C, {0x08, 0x09, 0}},
        {0x4B, {0x0A, 0x0B, 0}},
        {0x4E, {0x0A, 0x0B, 0}},
        {0x2D, {0x04, 0x03, 8}},
        {0x52, {0x04, 0x03, 8}},
        {0x54, {0x04, 0x03, 8}}
      }, usbIO, controlDevice));
    _streamer = Ptr<Streamer>(new USBBulkStreamer(usbIO, controlDevice, 0x82));
    
    uint16_t length = 2;
    if(!usbIO->controlTransfer(USBIO::FROM_DEVICE, USBIO::REQUEST_VENDOR, USBIO::RECIPIENT_DEVICE, TINTIN_CDK_USBIO_BOARD_REVISION, 0, 0, _boardRevision, length))
    {
      logger(LOG_ERROR) << "TintinCDKCamera: Failed to get board revision" << std::endl;
      return false;
    }
    
    logger(LOG_INFO) << "TintinCDKCamera: Board revision = " << (int)_boardRevision[0] << "." << (int)_boardRevision[1] << std::endl;
  }
  
  if(!_programmer->isInitialized() || !_streamer->isInitialized())
    return false;

  /// 2. Now add any board-specific parameters (optional)
  .
  .
  .
   
  /// 3. Now set configuration I/O support from hardware, if it present.
  configFile.setHardwareReader(std::bind(&TintinCDKCamera::_readConfigFromHardware, this, std::placeholders::_1, std::placeholders::_2, std::placeholders::_3));
  configFile.setHardwareWriter(std::bind(&TintinCDKCamera::_writeConfigFromHardware, this, std::placeholders::_1, std::placeholders::_2, std::placeholders::_3));
  
  /// 4. Always call the base class's _init(), which will 
  if(!ToFTintinCamera::_init())
    return false;
  
  /// 5. Initialize calibration information which is essentially which parameters define/affect different calibration sections (optional). This is useful for users of SDK who wish to create new camera profile configurations.
  {
    CalibrationInformation &calibInfo = _getCalibrationInformationStructure()[ToF_CALIB_SECT_COMMON_PHASE_OFFSET];
    Vector<String> params = {ILLUM_POWER_PERCENTAGE, DELAY_FB_CORR_MODE, DELAY_FB_DC_CORR_MODE};
    calibInfo.definingParameters.insert(calibInfo.definingParameters.end(), params.begin(), params.end());
  }
  
  {
    CalibrationInformation &calibInfo = _getCalibrationInformationStructure()[ToF_CALIB_SECT_TEMPERATURE];
    Vector<String> params = {ILLUM_POWER_PERCENTAGE};
    calibInfo.definingParameters.insert(calibInfo.definingParameters.end(), params.begin(), params.end());
  }
  
  {
    CalibrationInformation &calibInfo = _getCalibrationInformationStructure()[ToF_CALIB_SECT_NON_LINEARITY];
    Vector<String> params = {ILLUM_POWER_PERCENTAGE};
    calibInfo.definingParameters.insert(calibInfo.definingParameters.end(), params.begin(), params.end());
  }

  // 6. Any other initialization post call to _init() of parent class.
  .
  .
  .

  // 7. Return true to say initialization is successful.
  return true;
}
```
This _init() function is doing several steps as explained below:

1. _(Mandatory Step)_ Create an instance of [[Voxel::Streamer]] and [[Voxel::RegisterProgrammer]]. The device type for 'Tintin CDK' is a [Voxel::USBDevice](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1USBDevice.xhtml). 'Tintin CDK' has based on firmware, [UVC mode](https://en.wikipedia.org/wiki/USB_video_device_class) of operation or direct [USB mode](http://www.beyondlogic.org/usbnutshell/usb4.shtml) using control and bulk transfers. 

  * For UVC mode, [Voxel::TI::VoxelXUProgrammer](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1VoxelXUProgrammer.xhtml), and [Voxel::UVCStreamer](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1UVCStreamer.xhtml) are used as programmer and streamer. Note that '_programmer' and '_streamer' are pointers to base classes, and they are defined as protected member variables in [[Voxel::DepthCamera]].
  * For USB mode, [Voxel::TI::VoxelUSBProgrammer](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1VoxelUSBProgrammer.xhtml), and [Voxel::USBBulkStreamer](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1USBBulkStreamer.xhtml) are used. Here, [Voxel::USBIO](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1USBIO.xhtml) is created and passed to both of the above. Voxel::USBIO is a generic USB control/bulk transfer handler class.

2. _(Optional Step)_ If there any [[Voxel::Parameter]] to be defined then create and add them at this stage. Use [Voxel::DepthCamera::_addParameters()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1DepthCamera.xhtml#a677a46dca2838e514d3238fb19d3400e) function to add them.
3. _(Optional Step)_ If your board has flash storage which can be used to storage configuration information, then you can use [configFile.setHardwareReader()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1MainConfigurationFile.xhtml#ac92019989cb79e67ef5860163a9aea48), and [configFile.setHardwareWriter](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1MainConfigurationFile.xhtml#afda2ef2f661a2c30339e19b2b00e1674) functions to assign pointers to those function which can read/store data.
4. _(Mandatory Step)_ Call base class's _init() function. In this case, [Voxel::TI::ToFTintinCamera::_init()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFTintinCamera.xhtml#af894a732f4beedc37144927eec93cc89). This typically initializes the configuration, sets up all parameters from [DML](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1ParameterDMLParser.xhtml), and also chooses initial camera profile.
5. _(Optional Step)_ Add configuration related parameters for various calibration sections. These parameters are used to in the section [defining_params] of camera-profile configuration files. See [[Configuration Files]] for more information.
6. _(Optional Step)_ Do any further initializations here.
7. _(Mandatory Step)_ Return true if all steps were successful.

### A non-abstract class of [[Voxel::DepthCameraFactory]]
Create a non-abstract class by deriving from [[Voxel::DepthCameraFactory]]. For case of 'Tintin CDK', we will inherit from [Voxel::TI::ToFCameraFactoryBase](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCameraFactoryBase.xhtml). Voxel::TI::ToFCameraFactoryBase takes care of implementing two functions [Voxel::TI::ToFCameraFactoryBase::getChannels()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCameraFactoryBase.xhtml#ab4e4878a49db6720e4ce2b7d9ce12d31) and [Voxel::TI::ToFCameraFactoryBase::getFrameGenerator()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1TI_1_1ToFCameraFactoryBase.xhtml#a30d7e7620a1640564c3f2cc6fd58ab29), in a way which is specific to TI chipsets.
```c++
class TintinCDKCameraFactory: public ToFCameraFactoryBase
```
Now, in the constructor, specify which types of devices are handled by this factory, as follows:
```c++
TintinCDKCameraFactory::TintinCDKCameraFactory(const String &name): ToFCameraFactoryBase(name)
{
  _addSupportedDevices({
    DevicePtr(new USBDevice(TINTIN_CDK_VENDOR_ID, TINTIN_CDK_PRODUCT_BULK, "")),
    DevicePtr(new USBDevice(TINTIN_CDK_VENDOR_ID, TINTIN_CDK_PRODUCT_UVC, "")),
  });
}
```
Here, both bulk mode and UVC mode product IDs of 'Tintin CDK' are added. Now, we implement [Voxel::DepthCameraFactory::getDepthCamera()](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1DepthCameraFactory.xhtml#afcc1a3dab0fb873bf2d36157f4742fa9) function as follows:
```c++
DepthCameraPtr TintinCDKCameraFactory::getDepthCamera(DevicePtr device)
{
  if(device->interfaceID() == Device::USB)
  {
    USBDevice &d = (USBDevice &)*device;
    
    if(d.vendorID() == TINTIN_CDK_VENDOR_ID && 
      (d.productID() == TINTIN_CDK_PRODUCT_BULK || d.productID() == TINTIN_CDK_PRODUCT_UVC))
    {
      return DepthCameraPtr(new TintinCDKCamera(device));
    }
  }
  
  return 0;
}
```
Lastly, we need to create an C function, which will be used by [[Voxel::DepthCameraLibrary]] to instantiate this factory class.
```c++
extern "C" void SYMBOL_EXPORT getDepthCameraFactory(DepthCameraFactoryPtr &ptr)
{
  ptr = Dclass.epthCameraFactoryPtr(new TintinCDKCameraFactory("TintinCDK"));
}
```
Ensure that the string name "TintinCDK" is unique to this factory. Here, 'SYMBOL_EXPORT' is a macro which will ensure that this C function is exported and accessible by outside. It is set to [__declspec(dllexport)](https://msdn.microsoft.com/en-us/library/a90k134d.aspx) in case of Windows and [__attribute__((visibility("default")))](https://www.gnu.org/software/gnulib/manual/html_node/Exported-Symbols-of-Shared-Libraries.html) in case of Linux.

### Configuration Files
See [[Configuration Files]] for full example of main configuration file and camera profile configuration files formats for 'Tintin CDK'.

### Device Drivers
For Windows, one could use [SuiteUSB from CyPress](http://www.cypress.com/documentation/software-and-drivers/suiteusb-34-usb-development-tools-visual-studio) to create necessary .ini and .cat files for device, assuming your device uses USB interface. If the device has UVC (over USB) interface, then no device driver is necessary for Windows.

For Linux, one needs to just create a [udev rules](https://wiki.archlinux.org/index.php/Udev#Writing_udev_rules). For 'Tintin CDK', it is as follows:
```
SUBSYSTEM=="usb", ATTR{idVendor}=="0451", ATTR{idProduct}=="9105", MODE="0666"
SUBSYSTEM=="usb", ATTR{idVendor}=="0451", ATTR{idProduct}=="9106", MODE="0666"
```

### Create shared library
We provide a simple example using [CMake](http://www.cmake.org/) for building the shared library. 

```cmake
.
.
.
FIND_PACKAGE(TI3DToF 0.5.2 REQUIRED)
.
.
.
add_library(tintincdk SHARED
  TintinCDKCamera.cpp
  TintinCDKCameraFactory.cpp
  TintinCDKDownloaderFactory.cpp
  TintinEEPROMDownloader.cpp
  ${COMMON_LIB_FILES}
)

generate_export_header(tintincdk
  EXPORT_FILE_NAME "SymbolExports.h"
  EXPORT_MACRO_NAME SYMBOL_EXPORT
)

target_include_directories(tintincdk PUBLIC ${VOXEL_INCLUDE_DIRS} ${TI3DToF_INCLUDE_DIRS})

TARGET_LINK_LIBRARIES(tintincdk ${VOXEL_LIBRARIES} ${TI3DToF_LIBRARIES})
```

Here,
 
1. find_package() call searches for installed version of TI3DToF library and initializes ${VOXEL_INCLUDE_DIRS}, ${TI3DToF_INCLUDE_DIRS}, ${VOXEL_LIBRARIES} and ${TI3DToF_LIBRARIES} variables.
2. generate_export_header() creates the header file SymbolExports.h with SYMBOL_EXPORT macro defined in it, which was used in previous steps.
3. add_library(), target_include_directories() and target_link_libraries() are used add .cpp files, include Voxel and TI3DToF headers and libraries to build shared library for 'Tintin CDK'.
4. ${COMMON_LIB_FILES} is initialized to dllversion.rc file in case of Windows, so that the generated DLL file has appropriate version information. See [dllversion.rc.in](https://github.com/3dtof/voxelsdk-examples/blob/master/TintinCDK/dllversion.rc.in) for format of the .rc file. This dllversion.rc.in is converted to dllversion.rc by replacing '@...@' in it suitably with required version numbers and strings by CMake.

See [CMakeLists.txt](https://github.com/3dtof/voxelsdk-examples/blob/master/TintinCDK/CMakeLists.txt) for complete CMake configuration.
