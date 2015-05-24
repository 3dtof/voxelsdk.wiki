This section explains the process to build Voxel SDK source on Windows 7.

## Pre-requisites

Apart from the pre-requisites mentioned in [[Installation on Windows]], you need to install the following -

1. CMake - Download and install from [http://www.cmake.org/download/]
2. Git - Download and install from [http://git-scm.com/download/win]
3. Visual Studio 2013 Express Edition - Download and install from [http://go.microsoft.com/?linkid=9832256]. You'll to sign-in with a Microsoft account to download this.
4. CyAPI header and library from Cypress. Download ZIP file [http://www.cypress.com/?docID=47453]. You might need to register to download this ZIP file. Inside it, find CyAPI.h and CyAPI.lib and copy it to voxel-sdk/libti3dtof/TI3DToF folder, to be download later in the next section. CyAPI.lib needs to be of appropriate architecture (64-bit/32-bit)

WARNING: If you have any version of Voxel-SDK installed, kindly uninstall using the 'Programs and Features' option from your Windows Control Panel. Otherwise, it will interfere with the build.


### Optional Pre-requisites

There are two optional pre-requisites,

1. Doxygen -- for generating source documentation. Download and install from [http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.9.1-setup.exe]
2. SWIG -- for generating Python bindings.

To install SWIG (>= 3.0),

1. Download swigwin.3.x.y.zip from [http://prdownloads.sourceforge.net/swig/swigwin-3.0.5.zip]
2. Extract the ZIP to 'C:\Program Files'. After extraction, you should see all SWIG related files installed in 'C:\Program Files\swigwin-3.0.5'
3. Now, add 'C:\Program Files\swigwin-3.0.5' to 'Path' environment variable. To know how to set an environment variable, see [http://www.computerhope.com/issues/ch000549.htm].
4. To test whether SWIG is properly installed, open a command prompt (CMD) and run 'swig'. This should report an error similar to <pre>Must specify an input file. Use -help for available options</pre>

If you do not have SWIG installed, then while configuring libvoxel, you will get an error regarding SWIG not found. You can then launch the 'cmake-gui' and unselect 'GENERATE_PYTHON_BINDINGS'. This would avoid generation of Python bindings, but rest of the components will be built as is.

## Download source

Assuming you have access to Gitorious at TI [https://gitorious.design.ti.com/], and have set SSH access keys, do the following in Git Bash.

    mkdir voxel-sdk
    cd voxel-sdk
    git clone git@gitorious.design.ti.com:voxel-sdk/libvoxel.git ## Core Voxel-SDK library
    git clone git@gitorious.design.ti.com:voxel-sdk/libti3dtof.git ## For TI's depth camera support
    git clone git@gitorious.design.ti.com:voxel-sdk/libvoxelpcl.git ## For Voxel-PCL integration
    git clone git@gitorious.design.ti.com:voxel-sdk/libvoxel-apps.git ## For VoxelCLI and other apps

This would create a folder 'voxel-sdk' where the source code of Voxel-SDK all its components will be checked out from Gitorious.

If you cannot login using password, try install and use puttygen.exe to generate public and private SSH keys. Login into [https://gitorious.design.ti.com/] using your credential and register your public key. Once you add the public SSH key to Gitorious, run Git Clone on your PC to clone the files, but use your private SSH key.

## Build from source

Once the source code is download, you can use CMake to build each project as follows. Please note that these projects have inter-dependencies and need be built in the order - (a) libvoxel, (b) libti3dtof, (c) libvoxelpcl, (d) libvoxel-apps.

    cd voxel-sdk
    cd <project>
    mkdir build
    cd build
    cmake-gui ..

This would open an GUI with multiple options.

1. Click on 'Configure' and select 'Visual Studio 12 2013 Win64' for 64-bit build or 'Visual Studio 12 2013 Win32' for 32-bit build.
2. The messages related to configuration are shown in the window.
3. If it could not find PCL, edit PCL_DIR in the top list of parameters, and set it to 'cmake' directory present in the location where PCL is installed. E.g.: If you have installed PCL to <pre>C:/Program Files/PCL-1.7.2</pre> then, set PCL_DIR to <pre>C:/Program Files/PCL-1.7.2/cmake</pre>
4. Run configure again.
5. If it could not find Boost, add entry 'BOOST_LIBRARYDIR' of type 'PATH' and set it to <pre>C:/Program Files/PCL-1.7.2/3rdParty/Boost/lib64-msvc-12.0</pre> Also, set 'BOOST_INCLUDEDIR' of type 'PATH' to <pre>C:/Program Files/PCL-1.7.2/3rdParty/Boost</pre>
6. Run configure again
7. If it could not find VTK, set 'CMAKE_PREFIX_PATH' to <pre>C:/Program Files/PCL-1.7.2/3rdParty/VTK/lib/cmake/vtk-6.1</pre>
8. Run configure again
9. If it could not find Qt, set 'Qt5Widgets_DIR' to <pre>C:/Qt/Qt5.4.0/5.4/msvc2013_64/lib/cmake/Qt5Widgets</pre> assuming you have installed Qt5 in <pre>C:/Qt/Qt5.4.0</pre>
10. Run configure again. Now it should succeed.
11. Now click on 'Generate' to generate solution and projects for Visual Studio 2013
12. You can now either open '.sln' present in build directory and compile 'ALL_BUILD' or run in command line <pre>cmake --build . --target ALL_BUILD --config RelWithDebInfo</pre> The above command with build the target with debug information. If you want Release build without debug information, do the following in command line. <pre>cmake --build . --target ALL_BUILD --config Release</pre> In visual studio, you can right-click on the solution and go to Properties, and set the configuration to 'Release'. Then, build 'ALL_BUILD' project to build the whole solution in Release mode.

Do these steps for all the four projects checked out in the previous step.

## Running SDK programs

To run from compiled code as is, then you need to set a few environment variables in user/system (see [http://www.computerhope.com/issues/ch000549.htm]) or locally in the prompt or program where you intend to run an SDK program. To set environment variable in local command prompt, see [http://ss64.com/nt/set.html]. To set environment variable in Visual Studio to run an SDK program, see [http://stackoverflow.com/questions/14520786/visual-c-define-multiple-environment-variables-for-debug]. Due to a bug, in Visual Studio 2013, after you have set the required environment variables, you need to close the Visual studio and edit the ".user" file corresponding to the target, and replace all newlines within <LocalDebuggingEnvironment></LocalDebuggingEnvironment> with <code>&#x</code>d;<code>&#x</code>a;.

The following environment variables need to be set
<ol>
<li> Set PATH to include the following at the beginning - <pre> C:\Program Files\PCL 1.7.2\bin
 C:\Program Files\PCL 1.7.2\3rdParty\VTK\bin
 C:\Qt\Qt5.4.0\5.4\msvc2013_win64\bin
 <path_to_voxel_sdk_folder>\libvoxel\build\Voxel\<Config>
 <path_to_voxel_sdk_folder>\libvoxelpcl\build\Voxel\<Config>
</pre></li>
<li> Set VOXEL_FW_PATH to <pre><path_to_voxel_sdk_folder>\libti3dtof\build\TI3DToF\<Config></pre></li>
<li> Set VOXEL_CONF_PATH to <pre><path_to_voxel_sdk_folder>\libti3dtof\build\TI3DToF\<Config></pre></li>
<li> Set VOXEL_LIB_PATH to <pre><path_to_voxel_sdk_folder>\libti3dtof\build\TI3DToF\<Config></pre></li>
</ol>
In the above, 
1. <path_to_voxel_sdk_folder> needs to be replaced with absolute path of "voxel-sdk" folder in which all the four projects were cloned from GIT, in the previous step. 
2. <Config> needs to be replaced with the configuration used for compilation, e.g.: Release, RelWithDebInfo

## Installation

Installation is not necessary if you want to use or modify the SDK.

After successful build, you can simply run the following command to install directly. Please note that the installation of these projects have inter-dependencies and need be done in the order - (a) libvoxel, (b) libti3dtof, (c) libvoxelpcl, (d) libvoxel-apps, which is same as build order.
    cmake --build . --target INSTALL --config <Config>

In visual studio, build 'INSTALL' project for similar effect. In the above command, replace <Config> with 'Release' to install release build, and use 'RelWithDebInfo' if you indent to use it for debugging.

This would install to 
    C:\Program Files\<project>

{{note For this work, you need run the command prompt/visual studio with administrator privileges.}}

{{Warning If you are installing as explained here, make sure that you have not installed using the binary installer. If not, please uninstall it first and then install from source.}}

The following steps need to be taken manually for installation from source to be usable -

1. Please manually copy <pre>C:\Program Files\libti3dtof\lib\voxel\libti3dtof.dll ->  C:\Program Files\VoxelCommon\lib
 C:\Program Files\libti3dtof\lib\voxel\libti3dtof.lib ->  C:\Program Files\VoxelCommon\lib
 C:\Program Files\libti3dtof\lib\voxel\OPT9220A.dml -> C:\Program Files\VoxelCommon\conf
 C:\Program Files\libti3dtof\lib\voxel\OPT9220_0v27.fw -> C:\Program Files\VoxelCommon\fw
 C:\Program Files\libti3dtof\lib\voxel\OPT9221.dml -> C:\Program Files\VoxelCommon\conf
 C:\Program Files\libti3dtof\lib\voxel\OPT9221_0v6.tip -> C:\Program Files\VoxelCommon\fw</pre>
2. Set PATH in your environment variables (user or system or local command prompt), to include the following - <pre>C:\Program Files\PCL 1.7.2\bin
 C:\Program Files\PCL 1.7.2\3rdParty\VTK\bin
 C:\Qt\Qt5.4.0\5.4\msvc2013_win64\bin
 C:\Program Files\libvoxel\bin
 C:\Program Files\libvoxel\lib
 C:\Program Files\libvoxelpcl\lib
   </pre>

## Create Installable Packages

Creation of an installable is not necessary if you want to use or modify the SDK.

To create installable package, please ensure that 'NSIS' [http://nsis.sourceforge.net/] is installed in your system. Follow the steps given below.
1. Install (a) libvoxel, (b) libti3dtof, and (c) libvoxelpcl, using instructions given in the previous section on "Installation"
2. Now, run the following command by being in the 'libvoxel-apps/build' directory. <pre>cmake --build . --target PACKAGE --config Release</pre>

In visual studio, build 'PACKAGE' project for similar effect.

{{note For this work, you need run the command prompt/visual studio with administrator privileges.}}

This would create an installable package 'Voxel SDK-<version>-Win<arch>.exe' in the build directory.
