## Introduction

Streamer is a C++ class that functions as data source inside Voxel SDK. The section describes how to create a customized Streamer to capture from a new input device currently unsupported in Voxel SDK.  using OPT8320-CDK-EVM as an example, the data flow looks like:

   application <-- Rest of VoxelSDK <-- UVCStreamer <-- /dev/video  <-- UVC  <-- OPT8320 RTS5825

   application <-- Rest of VoxelSDK <-- USBBulkStreamer <-- libusb <-- usbio  <--  OPT8320 FX2

where '[UVCStreamer](https://github.com/3dtof/voxelsdk/blob/master/Voxel/UVC.h)' and '[USBBulkStreamer](https://github.com/3dtof/voxelsdk/blob/master/Voxel/USBBulkStreamer.h)' are pre-included in Voxel SDK, both are subclasses of `Streamer`, which we will talk about next.

## Streamer Interface

The [Streamer class](https://github.com/3dtof/voxelsdk/blob/master/Voxel/Streamer.h) is largely an abstract class with virtual methods that should be overridden by implementation-specific methods.  The only exceptions are the `start()` and `stop()` methods--if custom `start()` are `stop()` are required, override the private version of the same, `_start()` and `_stop()`.  These two methods should implement whatever interaction necessary to start and stop data streaming.  The rest of the methods that need to be implemented have the following meanings:

     bool isInitialized()               // check if the device is initialized
     bool isRunning()                   // check if device is already running
     bool start()                       // start the device
     bool capture(RawDataFramePtr &p)   // capture a raw data frame, and return it through p
     bool stop()                        // stops the device
     bool getSupportedVideoModes(Vector<VideoMode> &videoModes)  // return an array of supported modes.
     bool getCurrentVideoMode(VideoMode &videoMode)              // return current video mode
     bool setVideoMode(const VideoMode &videoMode)               // set video mode


## USBulkStreamer and UVCStreamer

In Voxelk SDK, `USBBulkStreamer` and `UVCStreamer` are two `Streamer` sub-classes implementing streaming through USB bulk endpoints and USB Video Class (UVC) protocol, respectively. `USBBulkStreamer` is used by OPT8241-CDK-EVM and OPT8320-CDK-EVM, as both use Cypress FX2 to convert DVP data stream into data packets that transfers to the host over USB bulk endpoint.  `libusb`, an open-source library that exports endpoint APIs to user land application, is required.  `libusb` is usually installed using your Linux distribution's package manager.  For example, to install `libusb` on Ubuntu, do:

     sudo apt-get install libusb-1.0

`UVCStreamer` is required if you are using [RTS5825](http://www.realtek.com.tw/products/productsView.aspx?Langid=1&PFid=44&Level=4&Conn=3&ProdID=347), which transfers data coming out of DVP to the host using the standard UVC protocol. Most Linux distribution has UVC support built-in as part of the kernel, so no additional kernel driver is necessary.  UVC camera should just enumerates as a device under the device tree: such as `/dev/video0`.

## Creating a SPIStreamer

Now let's see how one could approach at implementing a Streamer subclass called `SPIStreamer` to streams from SPI port. OPT8241-CDK-EVM and OPT8320-CDK-EVM both streams over SPI to the host, with the host being the SPI slave.  The control plane for both OPT8241-CDK-EVM and OPT8320-CDK-EVM is through I2C.

   application <-- Rest of VoxelSDK <-- SPIStreamer <--  /dev/spi <-- spi HW <-- OPT8320 SPI

Physical implementation of SPI can vary greatly in embedded systems.  Linux kernel driver however, unifies the implementation under a common device framework that ultimately has the SPI ports manifest under the /dev directory as something like this:

     /dev # ls -al /dev/spi*
     crw-rw----    1 root     root     153,   0 Jan  1 00:20 /dev/spidev1.0
     crw-rw----    1 root     root     153,   1 Jan  1 00:20 /dev/spidev1.2

The above lines are taken from an [online example.](https://armbedded.taskit.de/node/318).  Depending on your specific hardware platform and kernel driver implementation, the naming and major/minor versioning may be different.  Once SPI becomes accessible through the device enumeration like above, one can `open()`, `close()` these ports, use `ioctl()` to control these ports, and `read()` from and `write()` to them, as the [example](https://armbedded.taskit.de/node/318) shows.

To create the SPIStreamer class, first create SPIStreamer.h to look like this:

     /*
      * TI Voxel Lib component.
      *
      * Copyright (c) 2014 Texas Instruments Inc.
      */

     #ifndef SPI_STREAMER_H
     #define SPI_STREAMER_H

     // Include whatever you need to here....
     #include <stdint.h>
     #include <unistd.h>
     #include <stdio.h>
     #include <stdlib.h>
     #include <getopt.h>
     #include <fcntl.h>
     #include <sys/ioctl.h>
     #include <linux/types.h>
     #include <linux/spi/spidev.h>
     #include <Streamer.h>

     namespace Voxel
     {
     /**
      * \addtogroup IO
      * @{
      */

     class VOXEL_EXPORT SPIStreamer : public Streamer
     {
     protected:
 
       virtual bool _start();
       virtual bool _capture(RawDataFramePtr &p);
       virtual bool _stop();
  
     public:
       SPIStreamer(char *devpath);
  
       virtual ~USBBulkStreamer();
  
       virtual bool isInitialized();
  
       virtual bool setBufferSize(size_t bufferSize);
  
       virtual bool getSupportedVideoModes(Vector<VideoMode> &videoModes);
       virtual bool getCurrentVideoMode(VideoMode &videoMode);
       virtual bool setVideoMode(const VideoMode &videoMode);

     };
     /**
      * @}
      */

     }

     #endif // SPI_STREAMER_H

Now, edit `SPIStreamer.cpp` to filling the functions as required to operate SPI using `open()`, `close()`, `read()`, `write()` and `ioctl()` implement the required methods. Consult [this file](https://github.com/3dtof/voxelsdk/blob/master/Voxel/VideoMode.h) to understand VideoMode.

## Raw Frame Format

The raw data that comes across row by row, over DVP or SPI port, depending user configuration.  For OPT8241-CDK-EVM and OPT8320-CDK-EVM, they default to outputting through DVP (parallel) where data is then converted to USB packets.  If SPI is used, the data will come out serially, but also row by row, with a four '0xFF' sequence separating frames.  Consult [OPT9221 data sheet](http://www.ti.com/lit/ds/symlink/opt9221.pdf), Section 7.3.4.3.4 for SPI (also called SSI) detail.  

Interpretation of these data bytes depends on the Byte Mode selected.  There are 4-byte and 2-byte mode. The details are document in Section 7.3.4.1.1 and 7.3.4.1.2.



