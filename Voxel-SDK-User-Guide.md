Voxel SDK is a generic depth camera SDK. It has a pluggable architecture to add support to any depth camera. Currently, it has support for the following depth cameras:

* Voxel-14
* Voxel-D
* OPT8140-CDK ("Haddock")
* OPT8241-CDK ("Tintin")

This section provides a detailed documentation about Voxel SDK. Also, this explains and provides sample applications using the SDK.

## First Example: Capture from Depth Camera

We will use CMake build system in this example. Please install all pre-requisites as mentioned in ([[Build from source on Windows]]) for Windows environment and ([[Build from source on Linux]]) for Linux environment. To get the full example, download the latest version of DepthCapture example from https://github.com/3dtof/voxelsdk-examples/releases.

* First, let's create a directory 'DepthCapture'. 
* Now, let's define a CMake project in CMakeLists.txt,

```cmake
CMAKE_MINIMUM_REQUIRED(VERSION 2.8.11)
PROJECT(DepthCameraCapture)
```
* In order to use Voxel SDK in your application, you need to first let CMake find it and make it's headers and libraries available. To do so, add this line in CMakeLists.txt.

```cmake
FIND_PACKAGE(Voxel 0.1.0 REQUIRED)
```
* Voxel uses C++11. In Linux, GCC needs it to be explicitly mentioned:

```cmake
IF(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  ADD_DEFINITIONS(-std=c++11)
ENDIF()
```

* Now, let's define our application executable, as follows:

```cmake
ADD_EXECUTABLE(DepthCapture DepthCapture.cpp)
```
where DepthCapture.cpp is the actual application source code using the Voxel SDK.
* CMake needs to use Voxel SDK headers for DepthCapture executable. Also, it needs to link it to Voxel SDK libraries. This can be done as follows:

```cmake
TARGET_INCLUDE_DIRECTORIES(DepthCapture PUBLIC ${VOXEL_INCLUDE_DIRS})
TARGET_LINK_LIBRARIES(DepthCapture ${VOXEL_LIBRARIES})
```

* Let's now use Voxel SDK in DepthCapture.cpp. Include the Voxel CameraSystem as follows:

```c++
#include "CameraSystem.h"
using namespace Voxel;
```

* Now, in main(), do the following:

```c++
  CameraSystem sys;
 
  // Get all valid detected devices
  const Vector<DevicePtr> &devices = sys.scan();

  DevicePtr toConnect;
  
  // Find out the device to connect
  std::cout << "Detected devices: " << std::endl;
  for(auto &d: devices)
  {
    std::cout << d->id() << std::endl;
    
    if(d->interfaceID() == Device::USB)
    {
      USBDevice &usb = (USBDevice &)*d;
      
      if(usb.vendorID() == vid && (serialNumber.size() == 0 || usb.serialNumber() == serialNumber))
      {
        for(auto pid: pids)
          if(usb.productID() == pid)
            toConnect = d;
      }
    }
  }
  
  if(!toConnect)
  {
    std::cerr << "No valid device found for the specified VID:PID:serialnumber" << std::endl;
    return -1;
  }

  // Now we have a device to connect to. So, connect to it and get a DepthCamera
  DepthCameraPtr depthCamera = sys.connect(toConnect);

  // Check to see whether depth camera is instantiated and is initialized
  if(!depthCamera)
  {
    std::cerr << "Could not load depth camera for device " << toConnect->id() << std::endl;
    return -1;
  }

  if(!depthCamera->isInitialized())
  {
    std::cerr << "Depth camera not initialized for device " << toConnect->id() << std::endl;
    return -1;
  }
  
  std::cout << "Successfully loaded depth camera for device " << toConnect->id() << std::endl;

  // Register required type of callback as follows
  depthCamera->registerCallback(frametype, callbackfunction);
```

* Valid frame types are 

```c++
DepthCamera::FRAME_RAW_FRAME_UNPROCESSED
DepthCamera::FRAME_RAW_FRAME_PROCESSED
DepthCamera::FRAME_DEPTH_FRAME
DepthCamera::FRAME_XYZI_POINT_CLOUD_FRAME
```

* Callback function needs of the following signature:

```c++
void callbackfunction(DepthCamera &dc, const Frame &frame, DepthCamera::FrameType c);
```

where 'frame' is the required type of frame, one of RawFrame, DepthFrame or PointCloudFrame, based on the callback type. If callback type is DepthCamera::FRAME_RAW_FRAME_PROCESSED, then based on the depth camera type, a suitably processed RawFrame is given such as ToFRawFrame for Time-of-Flight depth cameras, etc.

* Callback function can be a lambda function as well.

* Now, all things are set, just need to start capture. To do so,

```c++
  depthCamera->start();
```
Return value is a boolean indicating whether capture started or not.

* To stop capture call,

```c++
  depthCamera->stop();
```


### Build this Example

Now, to build this example do the following in a terminal. This assumes you are in the directory where CMakeLists.txt and DepthCapture.cpp are present.

```bash
mkdir build
cd build
cmake-gui .. ## Configure and generate required project
```

Now, you can build the example directory in terminal, via

```bash
make # in Linux terminal
cmake --build . --target ALL_BUILD --config Release # in Windows terminal
```

Or, you can open the generated Visual studio solution in case of Windows and compile and build it from there. In case of Linux, you can choose your favourite development environment - Eclipse, Code::Blocks, KDevelop4 and build it.

WARNING: For debug build, make sure that Voxel SDK and its dependencies (especially PCL) are of debug mode. You can find debug version of PCL in [https://github.com/3dtof/pcl/releases/tag/1.7.2]. Note that debug version of these are not necessary if you use 'RelWithDebInfo' as the '--config' mode.

## Voxel SDK Architecture

As mentioned before, Voxel SDK has a pluggable architecture to add support for depth cameras. Detailed explanation of the architecture can be found in [[Voxel SDK Architecture]]

## Voxel SDK API Documentation

Voxel SDK API documentation is available [here](http://3dtof.github.io/voxelsdk-doc/index.xhtml)