Lens calibration is required to correct optical distortion caused because of lens. [See here for details](https://en.wikipedia.org/wiki/Distortion_(optics)). Note that this primarily causes distortion in X-Y coordinates of resulting 3D points from depth camera, and it does not affect Z coordinates.

## About Lens Distortion
As given in equations [here](https://en.wikipedia.org/wiki/Distortion_(optics)#Software_correction), optical distortion is modeled using coefficients k1, k2, k3, ..., and p1, p2, p3, ... As a reasonable approximation we will assume k4 = k5 = ... = 0 and p3 = p4 = ... = 0, and compute values for k1, k2, k3, p1 and p2.

In addition to these distortion coefficients, one needs to compute the [principal point (cx, cy)](https://en.wikipedia.org/wiki/Cardinal_point_(optics)#Principal_planes_and_points) which should be ideally the central pixel of the image but in practice need not be due to lens mounting errors. Also, focal length in terms of number of pixels is given by (fx, fy). Note that a lens has only one focal length, F. However, if the pixels on camera sensor are rectangular then fx and fy which are actually fx = F*sx, and fy = F*sy will be different. Here, sx is the number of pixels per unit length along X-axis. sy is similarly defined along Y-axis. If pixels are actually square then fx and fy should be numerically close to each other. See [Learning OpenCV, pp 373](https://books.google.ch/books?id=seAgiOfu2EIC&lpg=PA373&pg=PA373#v=onepage&q&f=false) for more information.

To summarize, lens calibration would require computation of 

* distortion coefficients k1, k2, k3, p1 and p2, 
* principal point (cx, cy)
* focal lengths (fx, fy)

## Correction of Lens distortion
Please observe that [the equations](https://en.wikipedia.org/wiki/Distortion_(optics)#Software_correction) map from undistorted X-Y to distorted X-Y whereas for correcting this distortion reverse mapping is needed. In Voxel SDK's [Voxel::PointCloudTransform::_screenToNormalizedScreen()](https://github.com/3dtof/voxelsdk/blob/master/Voxel/PointCloudTransform.cpp#L75), we have implemented an iterative algorithm to do this.

## Computation of Lens Calibration







