[Voxel::CameraSystem](http://3dtof.github.io/voxelsdk-doc/classVoxel_1_1CameraSystem.xhtml) is typically the first class to be instantiated from Voxel SDK and last object to be destroyed.

It provides simple APIs for scanning for (scan() function), connecting to (connect() function) and disconnecting from (disconnect() function) depth cameras. The following code snippet illustrates use of these functions.

> **IMPORTANT**: Instance of camera system instance should not be deleted before all depth camera instances `connected' by it are disconnected.

```c++
.
.
.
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