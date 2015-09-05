This section explains the procedure to compile Voxel-SDK from source on Ubuntu 14.04 LTS.

## Pre-requisites

Apart from the pre-requisites mentioned in [[Installation on Linux]], you need to install the following -

1. CMake
2. Git
3. G++ 4.8 or later

All the above should be easy to install via apt-get.

```bash
sudo apt-get install cmake git g++
```

WARNING: It is recommended to not install DEB packages if you are building from source and using Voxel SDK. If DEB packages are already installed please uninstall them by running the following command -

```bash
sudo dpkg -P libvoxel libvoxel-dev libvoxel-python libvoxel-pcl libvoxel-pcl-dev libvoxel-test libti3dtof libti3dtof-dev libvoxel-apps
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
sudo apt-get install swig3.0*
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

1. Set VOXEL_FW_PATH to `<path_to_voxel_sdk_folder>\build\TI3DToF\ `
2. Set VOXEL_CONF_PATH to `<path_to_voxel_sdk_folder>\build\TI3DToF\ `
3. Set VOXEL_LIB_PATH to `<path_to_voxel_sdk_folder>\build\TI3DToF\ `

In the above, `<path_to_voxel_sdk_folder>` needs to be replaced with absolute path of "voxel-sdk" folder cloned from GIT, in the previous step.

## Installation

Installation is not necessary to use or modify the Voxel SDK.

After successful build, you can simply run the following command by being in 'voxel-sdk/build' to install directly,

```bash
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr ..
sudo make install
```

It is recommended to use the binary DEB packages if you want to install.

WARNING: If you are installing as explained here, make sure that you have not installed DEB packages. If not, please uninstall them first and then install from source.

## Create Installable Packages

Creation of installation packages is not necessary to use or modify the Voxel SDK.

To create DEB packages, please ensure that 'dpkg-dev' is already installed. If not, run

```bash
sudo apt-get install dpkg-dev
```

Now, run the following command by being in the 'voxel-sdk/build' directory.

```bash
. make_deb.sh
```

This would create DEB packages in the 'voxel-sdk/build' directory.