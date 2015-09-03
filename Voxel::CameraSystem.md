[Voxel::CameraSystem](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1CameraSystem.xhtml) is typically the first class to be instantiated from Voxel SDK and last object to be destroyed. It can be used to create the following:

1. [[Voxel::DepthCamera]] instances (derived non-abstract) specific for supported boards.
2. [[Voxel::Filter]] instances with desired filter names.
3. [[Voxel::Downloader]] instances for writing/reading bulk data to supported boards.

## [[Voxel::DepthCamera]] Handling
It provides simple APIs for scanning for (scan() function), connecting to (connect() function) and disconnecting from (disconnect() function) depth cameras. The following code snippet illustrates use of these functions.

> **IMPORTANT**: Instance of camera system instance should not be deleted before all depth camera instances `connected' by it are disconnected.

```c++
.
.
.
// Outside any function including main()...
#include <CameraSystem.h>
using namespace Voxel;
.
.
.
// Instantiate camera system inside your function...
CameraSystem sys;

// Get devices
Vector<DevicePtr> devices = sys.scan();

// No valid depth camera devices?
if(devices.size() == 0)
  return;

// Pick a device
DevicePtr device = devices[0]; // Arbitrarily first one.

// To pick based on VID, PID and serial number, in case of USB device do the following:
// Here 'vid', 'pid', 'serialNumber' are not defined. There are to be defined by you.
for(auto &d: devices)
{
  if(d->interfaceID() == Device::USB)
  {
    USBDevice &usb = (USBDevice &)*d;
    
    if(usb.vendorID() == vid && usb.serialNumber() == serialNumber && usb.productID() == pid)
    {
       device = d;
       break;
    }
  }
}

// Now, the device can be connected to get depth camera
DepthCameraPtr depthCamera = sys.connect(device);

// Got non-null depth camera?
if(!depthCamera)
  return;

// Success! Do what is needed with the depth camera
.
.
.

// Time to disconnect!
if(!sys.disconnect(depthCamera)) // Disconnect not successful?
  return;

// Successfully disconnected! Now, it is safe to have CameraSystem instance destroyed.
.
.
.
```
Please have a look at [https://github.com/3dtof/voxelsdk-examples/tree/master/DepthCapture] for a detailed example.

## [[Voxel::Filter]] Handling
[[Voxel::Filter]] provides a simple mechanism for data filtering/processing at various stages of [data pipeline](Voxel::DepthCamera#data-pipeline) of [[Voxel::DepthCamera]]. Each [[Voxel::Filter]] is identified uniquely by a name. Using CameraSystem, one can get list of supported filters by getSupportedFilters() API. For each filter, one can get a description from getFilterDescription() API in CameraSystem. To create a filter, use createFilter() API. Please refer to [[Voxel::DepthCamera]] for ways to use a filter.

> [Voxel::FilterDescription](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1FilterDescription.xhtml) tells which frame types are supported by a given filter. Only supported frame types can be used in createFilter() API for a given filter.

## [[Voxel::Downloader]] Handling
[[Voxel::Downloader]] specific to boards, can be created using CameraSystem API. getProgrammableDevices() can be used to get a list of supported programmable devices. A [[Voxel::Downloader]] instance for any of those devices can be created using getDownloader() API. Unlike [[Voxel::DepthCamera]], there is no disconnect() method required for [[Voxel::Downloader]]. When the [[Voxel::Downloader]] instance goes out of scope, it gets automatically destroyed.

```c++
Vector<DevicePtr> devices = sys.getProgrammableDevices();

if(devices.size() == 0)
  return;

DownloaderPtr downloader = sys.getDownloader(devices[0]);

if(!downloader)
  return;

// Successfully created downloader. Do what needs to be done with it below...
.
.
.
```