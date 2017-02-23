This section explains the procedure to compile Voxel-SDK from source on Ubuntu 14.04 LTS.

## Pre-requisites

Apart from the pre-requisites mentioned in [[Installation on Linux]], you need to install the following -

1. CMake 2.8.13 or later.
2. Git
3. G++ 4.8 or later

For Git and G++, do the following -

```bash
sudo apt-get install git g++
```

For cmake, do the following -
```bash
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:george-edison55/cmake-3.x
sudo apt-get update
sudo apt-get install cmake
```

This will install CMake 3.2 version.

WARNING: It is recommended to not install DEB packages if you are building from source and using Voxel SDK. If DEB packages are already installed please uninstall them by running the following command -

```bash
sudo dpkg -P libvoxel libvoxel-dev libvoxel-python libvoxel-pcl libvoxel-pcl-dev libvoxel-test libti3dtof libti3dtof-dev libvoxel-apps libvoxel-util
```

### Optional Pre-requisites

There are two optional pre-requisites,

1. Doxygen -- for generating source documentation
2. Graphviz -- for generating class heirarchy images in Doxygen
3. SWIG -- for generating Python bindings

To install doxygen and graphviz, please run

```bash
sudo apt-get install doxygen graphviz
```

To install SWIG (>= 3.0), please run

```bash
sudo apt-add-repository ppa:hlprasu/swig-trusty-backports
sudo apt-get install swig3.0* python-dev
sudo ln -s /usr/bin/swig{3.0,}
```

If you do not have SWIG installed, then while configuring libvoxel, you will get an error regarding SWIG not found. You can then launch the 'cmake-gui' and unselect 'GENERATE_PYTHON_BINDINGS'. This would avoid generation of Python bindings, but rest of the components will be built as is.

## Download source

To download the voxel-SDK run:

```bash
git clone https://github.com/3dtof/voxelsdk.git
```
This will checkout the source code of the core SDK as well as other components.

The repository has 5 subfolders:

1. Voxel - the Core Voxel-SDK library
2. TI3DToF - For TI's depth camera support
3. VoxelPCL - For Voxel-PCL integration
4. App - For VoxelCLI and other apps
5. Test - For individual test programs

## Build from source

Once the source code is downloaded, you can use CMake to build the code as follows -

```bash
cd voxel-sdk
mkdir build
cd build
export CMAKE_PREFIX_PATH=$PWD:$CMAKE_PREFIX_PATH
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j2
```
 
This would build the code in release mode. If you require debug build, do

```bash
cmake -DCMAKE_BUILD_TYPE=Debug ..
make -j2
```

## Running from source

To run from built source, you need to set a few environment variables, mentioned below.
```bash
export VOXEL_SDK_PATH=/path/to/sdk/source/build
export PATH=$VOXEL_SDK_PATH/lib:$VOXEL_SDK_PATH/bin:$PATH
export PYTHONPATH=$VOXEL_SDK_PATH/lib/python2.7:$PYTHONPATH
```
In the above, `/path/to/sdk/source/build` needs to be replaced with absolute path of "build" folder within "voxel-sdk" folder cloned from GIT, in the previous step. Note that PYTHONPATH needs to be set only if you plan to use the Python API of the SDK.

For each board, you need to copy the .rules file to etc/udev/rules.d. If you are presently in the build directory, use the following:
```bash
cd ../TI3DToF/boards/<board name>/
sudo cp 72-<board name>.rules /etc/udev/rules.d/
sudo udevadm control --reload
```
Replace board name with the name of the board that you want to use (if you're using the Tintin CDK, use TintinCDK in place of board name). 


## Running from installation
From the build directory, to install, do 
```bash
make install
```
You should be able to notice that /usr/local got populated with the appropriate files. To run from installation, you need to set a few environment variables, mentioned below.
```bash
export VOXEL_SDK_PATH=/usr/local #This is the default installation path
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$VOXEL_SDK_PATH/lib
export PYTHONPATH=$VOXEL_SDK_PATH/lib/python2.7:$PYTHONPATH
export PATH=$VOXEL_SDK_PATH/bin:$PATH
```

## Create Installable Packages

Creation of installation packages is not necessary to use or modify the Voxel SDK.

To create DEB packages, please ensure that 'dpkg-dev' is already installed. If not, run

```bash
sudo apt-get install dpkg-dev
```

Now, run the following command by being in the 'voxel-sdk' directory.

```bash
./build-all-deb.sh 0.5.7
```

Here, replace 0.5.7, to correspond to the version (major.minor.patch) of Voxel SDK being built. See voxel-sdk/CMakeLists.txt and get the version number.

This would create DEB packages in the 'packages' directory outside the 'voxel-sdk' directory.