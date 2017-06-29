Streamer is a C++ class that functions as data source inside Voxel SDK.  USBBulkStreamer and UVCStreamer are two sub-classes of Streamer implementing streaming through USB bulk endpoints and USB Video Class (UVC) protocol, respectively. 
USBBulkStreamer is used by OPT8241-CDK-EVM and OPT8320-CDK-EVM, as both use Cypress FX2 to convert DVP data stream into data packets that transfers to the host over USB bulk endpoint.  LIBUSB, an open-source library that exports endpoint APIs to userland application, is required.  LIBUSB is usually installed using your Linux distribution's package manager.  For example, to install libusb on Ubuntu, do:

     sudo apt-get install libusb-1.0

UVCStreamer is required if you are using [RTS5825](http://www.realtek.com.tw/products/productsView.aspx?Langid=1&PFid=44&Level=4&Conn=3&ProdID=347), which transfers data coming out of DVP to the host using the standard UVC protocol. Most Linux distribution has UVC support built-in as part of the kernel, so no additional kernel driver is necessary.  UVC camera should just enumerates as a device under the device tree: such as /dev/video0.

The purpose of this wiki is to describe how to subclass Streamer to capture from different input port (e.g., SPI).

The job of Streamer is to capture raw frames from some physical input source, usually through a user-land driver or kernel driver.  For instance, the USBBulkStreamer captures data from USB bulk endpoints through libusb, a user-land driver; the UVCStreamer captures data fro

Raw frames coming from TI 3D-TOF devices, whether they are from DVP or SPI, should confirm to the  TOF data source.