This section explains the procedure to compile Voxel-SDK from source on Ubuntu 14.04 LTS.

## Pre-requisites

Apart from the pre-requisites mentioned in [[Installation on Linux]], you need to install the following -

1. CMake
2. Git
3. G++ 4.8 or later

All the above should be easy to install via apt-get.
    sudo apt-get install cmake git g++

WARNING: It is recommended to not install DEB packages if you are building from source and using Voxel SDK. If DEB packages are already installed please uninstall them by running the following command -
    sudo dpkg -P libvoxel libvoxel-dev libvoxel-python libvoxel-pcl libvoxel-pcl-dev libvoxel-test libti3dtof libti3dtof-dev libvoxel-apps

### Optional Pre-requisites

There are two optional pre-requisites,
1. Doxygen -- for generating source documentation
2. SWIG -- for generating Python bindings

To install doxygen, please run
    sudo apt-get install doxygen

To install SWIG (>= 3.0), please run
    sudo apt-add-repository ppa:hlprasu/swig-trusty-backports
    sudo apt-get install swig3.0*
    sudo ln -s /usr/bin/swig{3.0,}


If you do not have SWIG installed, then while configuring libvoxel, you will get an error regarding SWIG not found. You can then launch the 'cmake-gui' and unselect 'GENERATE_PYTHON_BINDINGS'. This would avoid generation of Python bindings, but rest of the components will be built as is.

## Download source

Assuming you have access to Gitorious at TI [https://gitorious.design.ti.com/], create a directory by name say 'voxel-sdk', and do the following -

    cd voxel-sdk
    git clone git@gitorious.design.ti.com:voxel-sdk/libvoxel.git ## Core Voxel-SDK library
    git clone git@gitorious.design.ti.com:voxel-sdk/libti3dtof.git ## For TI's depth camera support
    git clone git@gitorious.design.ti.com:voxel-sdk/libvoxelpcl.git ## For Voxel-PCL integration
    git clone git@gitorious.design.ti.com:voxel-sdk/libvoxel-apps.git ## For VoxelCLI and other apps

This would checkout source code of core SDK as well as other components.

## Build from source

Once the source code is downloaded, you can use CMake to build the code. For each project, do the following. Please note that you need to build the projects, in the order - libvoxel, libti3dtof, libvoxelpcl, libvoxel-apps.

    cd voxel-sdk
    cd <project>
    mkdir build
    cd build
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make -j2
 
This would build the code in release mode. If you require debug build, do 
    cmake -DCMAKE_BUILD_TYPE=Debug ..
    make -j2

## Running from source

To run from built source, you need to set a few environment variables, mentioned below.

<ol>
<li> Set VOXEL_FW_PATH to <pre><path_to_voxel_sdk_folder>\libti3dtof\build\TI3DToF\</pre></li>
<li> Set VOXEL_CONF_PATH to <pre><path_to_voxel_sdk_folder>\libti3dtof\build\TI3DToF\</pre></li>
<li> Set VOXEL_LIB_PATH to <pre><path_to_voxel_sdk_folder>\libti3dtof\build\TI3DToF\</pre></li>
</ol>
In the above, <path_to_voxel_sdk_folder> needs to be replaced with absolute path of "voxel-sdk" folder in which all the four projects were cloned from GIT, in the previous step.

## Installation

Installation is not necessary to use or modify the Voxel SDK.

After successful build, you can simply run the following command to install directly,
    cd voxel-sdk
    cd <project>
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr ..
    sudo make install

It is recommended to use the binary DEB packages if you want to install.

{{Warning If you are installing as explained here, make sure that you have not installed DEB packages. If not, please uninstall them first and then install from source.}}

## Create Installable Packages
Creation of installation packages is not necessary to use or modify the Voxel SDK.

To create DEB packages, please ensure that 'dpkg-dev' is already installed. If not, run
    sudo apt-get install dpkg-dev

Now, run the following command by being in the '<project>/build' directory.
    . make_deb.sh

This would create DEB packages in the '<project>/build' directory. Do this for all the four projects 'libvoxel', 'libti3dtof', 'libvoxelpcl' and 'libvoxel-apps'.
