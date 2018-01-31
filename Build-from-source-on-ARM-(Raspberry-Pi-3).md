VoxelSDK has been optimised for ARM systems. This section explains the procedure to compile VoxelSDK from source on a Raspberry Pi running Ubuntu MATE 16.04 LTS. 

## Downloading Ubuntu MATE

[Download](https://ubuntu-mate.org/download/) UbuntuMATE 16.04 LTS image into your Ubuntu Linux box and unzip the *.img.xz file:

```bash
     xz -d filename.img.xz
```
where filename.img.xz is the downloaded image.

## Program Micro SD Card

The next step  is program the image into the micro SD card.  Insert the micro SD card into your Ubuntu Linux PC and check the SD card’s assigned device name this way:

```bash
    dmesg | tail  
```
Usually you should see something like mmcblk0 or sdc. Remember the device name. Eject or unmount the micro SD card, and then program the micro SD card using this command:
```bash
    dd if=filename.img of=/dev/mmblk0 bs=1M
```
Replace filename and mmblk0 with your own filename and device name.

## Check Disk Partitions

The Ubuntu Mate image downloaded may not be configured to use of the full storage capacity of your micro SD card. To ensure the full storage capacity is used, run gparted:
```bash
    sudo apt-get install gparted
    sudo gparted
```
Click on the Linux partition (not the boot partition), and select Check from the menu, and option will be provided to resize the selected partition to the full capacity.

## Booting the Image

Once programming is completed, insert the micro SD card into RPi3 and power it up with HDMI and USB keyboard and mouse connected.  Answer a series of questions and enable WiFi connection. WiFi may become disconnected, but no worries, just reboot. When booting and general OS setup is completed, login and create a subdirectory Software at the home directory to keep all the new software we will download:

```bash
    cd
    mkdir Software
```
## Setup Swapfile

Create a swap file to supplement the limited 1GB RAM available on RPi3. A swap file is space on the storage device used as virtual memory, useful in compiling massive projects.

First, check that there is no active swap by entering the command:
```bash
   free -h
```
Create a 2 GB swap file by the following commands:
```bash
     sudo fallocate -l 2G /swapfile
     ls -lh /swapfile   # Check that the file is indeed 2GB
     sudo chmod 600 /swapfile  # Make the file only accessible to root
     sudo mkswap /swapfile  # Identifies the file as swap space
     sudo swapon /swapfile  # Enables swap file
     sudo swapon --show    # Verifies that the swap file is working

```
To make the swap permanent, add the below line to /etc/fstab and reboot:

```bash
     /swapfile   none   swap   sw   0   0
```
## Setup Prerequisites
To prepare the software development on RPi3 we need setup some prerequisite tools:

```bash
     sudo apt-get update
     sudo apt-get install git build-essential linux-libc-dev
     sudo apt-get install cmake cmake-gui swig3.0
     sudo apt-get install libusb-1.0-0-dev libusb-dev libudev-dev
     sudo apt-get install mpi-default-dev openmpi-bin openmpi-common  
     sudo apt-get install libflann1.8 libflann-dev
     sudo apt-get install libeigen3-dev
     sudo apt-get install libboost-all-dev
     sudo apt-get install libvtk5.10-qt4 libvtk5.10 libvtk5-dev
     sudo apt-get install libqhull* libgtest-dev
     sudo apt-get install freeglut3-dev pkg-config
     sudo apt-get install libxmu-dev libxi-dev 
     sudo apt-get install mono-complete
     sudo apt-get install qt-sdk openjdk-8-jdk openjdk-8-jre
```
## Build Point Cloud Library
Point Cloud Library is needed by Voxel SDK, and can be obtained by:

```bash
     sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
     sudo apt-get update
     git clone https://github.com/PointCloudLibrary/pcl.git
```
Now you should find pcl in the ~/Software directory.  Create a release directory and follow the cmake build process:

```bash
     mkdir release
     cd release
     cmake -DCMAKE_BUILD_TYPE=None -DCMAKE_INSTALL_PREFIX=/usr 
           -DBUILD_GPU=ON -DBUILD_apps=ON -DBUILD_examples=ON 
           -DCMAKE_INSTALL_PREFIX=/usr ..
     make
```
The make will take over 7 hours. Once the build finishes, install it by:

```bash
     sudo make install
```
## Build Voxel SDK
In the same Software directory, clone Voxel SDK:
```bash
     cd ~/Software
     git clone https://github.com/3dtof/voxelsdk.git
```
Go the voxelsdk directory and edit the top level CMakeList.txt with the below change:
```bash
     # set(ARCH ${CMAKE_SYSTEM_PROCESSOR})
     set(ARCH armhf)
```
and

```bash
     #add_definitions(-msse2 -pthread -std=c++11 -fPIC -ffast-math)
     add_definitions(-pthread -std=c++11 -fPIC -ffast-math -fpermissive)
```
Also the CMakeList.txt in the VoxelPCL subdirectory change the “wily” option by removing “1.7” from all the libpcl-*1.7, then change “wily” to “xenial”. (Note: Ubuntu 16.04 codename is “xenial”).

Create a build directory and run cmake-gui:
```bash
     mkdir build
     cd build
     cmake-gui ..
```

Change CMAKE_INSTALL_PREFIXto /usr, and make all Python to use Python 2.7 include and library instead of Python 3.5m. After you made these changes, click Configure and then Generate to create the makefile.

To build Voxel SDK enter:
```bash
     make
```

During build you may get an error about duplicated “standard container” macro definition between one in swig3.0 and one in Voxel SDK–resolve it by commenting out the problematic macro in the Voxel SDK SWIG directory.

After a successful build, install Voxel SDK by:
```bash
     sudo make install
```

This will install need header files to /usr/include/voxel-<version> and libraries to /usr/lib/voxel. Create a symbolic link as follow:
```bash
     sudo ln -s /usr/include/voxel-<version> /usr/include/voxel
```
Replace <version> by the version number of the VoxelSDK code. 