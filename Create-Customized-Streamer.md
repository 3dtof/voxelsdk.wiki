## Introduction

Streamer is a C++ class that functions as data source inside Voxel SDK. The section describes how to create a customized Streamer to capture from different input port (e.g., SPI).  

## Streamer Interface

The [Streamer class](https://github.com/3dtof/voxelsdk/blob/master/Voxel/Streamer.h) is largely an abstract class with virtual methods that should be overridden by implementation-specific methods.  The only exceptions are the `start()` and `stop()` methods--if custom `start()` are `stop()` are required, override the private version of the same, `_start()` and `_stop()`.  These two methods should implement whatever interaction necessary to start and stop data streaming.

## USBulkStreamer and UVCStreamer

`USBBulkStreamer` and `UVCStreamer` are two `Streamer` sub-classes implementing streaming through USB bulk endpoints and USB Video Class (UVC) protocol, respectively. `USBBulkStreamer` is used by OPT8241-CDK-EVM and OPT8320-CDK-EVM, as both use Cypress FX2 to convert DVP data stream into data packets that transfers to the host over USB bulk endpoint.  `libusb`, an open-source library that exports endpoint APIs to user land application, is required.  `libusb` is usually installed using your Linux distribution's package manager.  For example, to install `libusb` on Ubuntu, do:

     sudo apt-get install libusb-1.0

`UVCStreamer` is required if you are using [RTS5825](http://www.realtek.com.tw/products/productsView.aspx?Langid=1&PFid=44&Level=4&Conn=3&ProdID=347), which transfers data coming out of DVP to the host using the standard UVC protocol. Most Linux distribution has UVC support built-in as part of the kernel, so no additional kernel driver is necessary.  UVC camera should just enumerates as a device under the device tree: such as `/dev/video0`.

