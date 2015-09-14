Voxel SDK consists of three primary types of components

1. [[Voxel Libraries]]
2. [[Configuration Files]]
3. [[Firmware Files]]

## Environment Variables
Three path variables are used in Voxel library. They are

1. VOXEL_LIB_PATH, for paths to board-specific libraries.
2. VOXEL_CONF_PATH, for paths to configurations files.
3. VOXEL_FW_PATH, for paths to firmware files.

Use ':' for separating multiple paths in case of Linux and ';' in case of Windows.

Apart from these, 'PATH' variable in case of Windows needs to point to paths containing Voxel library and TI3DToF library (See [[Voxel Libraries]] for more information about these libraries). In case of Linux, the appropriate environment variable is 'LD_LIBRARY_PATH'.

## Coding Conventions
See API documentation [here](http://3dtof.github.io/voxelsdk-doc/index.xhtml) for coding conventions.

## Python bindings
We use [SWIG](http://www.swig.org/) to generate Python bindings for the Voxel library. Note that the Python bindings are only for the Voxel library and not TI3DToF library or other board-specific libraries.

All classes in the Voxel library are available by doing
```python
import Voxel
```
For instance, one can do
```python
import Voxel
sys = Voxel.CameraSystem()
devices = sys.scan()

for d in devices:
  print d.id()
```
to scan for all the devices and print their IDs. To connect to the first detected depth camera,
```python
import Voxel
import sys

camsys = Voxel.CameraSystem()
devices = camsys.scan()

if len(devices) == 0:
  sys.exit(1)

depthCamera = camsys.connect(devices[0])
print 'DepthCamera ID = ', depthCamera.id()
```
