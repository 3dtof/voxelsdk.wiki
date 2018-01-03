Lens calibration is required to correct optical distortion caused because of lens. [See here for details](https://en.wikipedia.org/wiki/Distortion_(optics)). Note that this primarily causes distortion in X-Y-Z coordinates of resulting 3D points from depth camera, and it does not affect R (radial distance measured).

## About Lens Distortion
As given in equations [here](https://en.wikipedia.org/wiki/Distortion_(optics)#Software_correction), optical distortion is modeled using coefficients k1, k2, k3, ..., and p1, p2, p3, ... As a reasonable approximation we will assume k4 = k5 = ... = 0 and p3 = p4 = ... = 0, and compute values for k1, k2, k3, p1 and p2.

In addition to these distortion coefficients, one needs to compute the [principal point (cx, cy)](https://en.wikipedia.org/wiki/Cardinal_point_(optics)#Principal_planes_and_points) which should be ideally the central pixel of the image but in practice need not be due to lens mounting errors. Also, focal length in terms of number of pixels is given by (fx, fy). Note that a lens has only one focal length, F. However, if the pixels on camera sensor are rectangular then fx and fy which are actually fx = F×sx, and fy = F×sy will be different. Here, sx is the number of pixels per unit length along X-axis. sy is similarly defined along Y-axis. If pixels are actually square then fx and fy should be numerically close to each other. See [Learning OpenCV, pp 373](https://books.google.ch/books?id=seAgiOfu2EIC&lpg=PA373&pg=PA373#v=onepage&q&f=false) for more information.

To summarize, lens calibration would require computation of 

* distortion coefficients k1, k2, k3, p1 and p2, 
* principal point (cx, cy)
* focal lengths (fx, fy)

From now on, We will refer to these collectively as lens calibration parameters.

## Correction of Lens distortion
Please observe that [the equations](https://en.wikipedia.org/wiki/Distortion_(optics)#Software_correction) map from undistorted X-Y to distorted X-Y whereas for correcting this distortion reverse mapping is needed. In Voxel SDK's [Voxel::PointCloudTransform::_screenToNormalizedScreen()](https://github.com/3dtof/voxelsdk/blob/master/Voxel/PointCloudTransform.cpp#L75), we have implemented an iterative algorithm to do this.

## Computation of Lens Calibration
We will provide here two different methods to compute lens calibration.

### Method 1
This method uses only the amplitude information from depth camera. Here, steps are as follows:

1. Create a chess board like black-white box pattern with fixed number of boxes along X and Y.
2. Hold the chess board still in front of depth camera such that all the black-white boxes are visible via depth camera.
3. Capture amplitude image for about 200 or more frames and compute an average image of the same.
4. Identify and mark every corner point of black-white boxes on the amplitude image. You can use [OpenCV's findChessboardCorners()](http://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#bool findChessboardCorners(InputArray image, Size patternSize, OutputArray corners, int flags)) to do this. See [here](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html#setup) for a sample Python code using OpenCV library for this purpose.
5. Repeat steps 2 to 4 by holding the board at different angles so that chess board corners are visible at different parts of the generated amplitude image. Repeat it for 8 to 10 different cases.
6. Use [OpenCV's calibrateCamera()](http://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#calibratecamera) to compute the lens calibration parameters.

See [here](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html#setup) for a step-by-step example of this procedure. This link is for a regular camera and not depth camera. However, by using only amplitude image of depth camera we are effectively using it like a regular camera.

### Method 2
Here, we will use amplitude and phase information together to acquire two captures and do lens calibration without a chess board pattern.  This method assumes some preconditions:

A.  The camera optical axis is perpendicular to a flat wall.
B.  The camera can traverse along the optical axis accurately.
C.  The lens has a circular aperture.
D.  The camera's tangential distortion is negligible.
E.  The camera's optical center is already known. 

With the above assumptions, the calibration steps are as follow:

1. Acquire phase at two positions. Acquire sufficient frames and compute the temporal mean of the phase at both the positions. Compute deltaPhase, which is the difference in mean phase for all pixels for the two positions. 
2. Find the "normal" pixel, (Nx, Ny), which is the pixel with the smallest deltaPhase between the two positions. 
3. For every pixel (x, y), compute direction cosines by cosTheta = deltaPhase(Nx, Ny) / deltaPhaseAvg(x, y).
4. Translate cosTheta to (Cx, Cy) and find tanTheta
5. Estimate lens parameter f, k1, k2, k3 by fitting polynomial to tanTheta = f*r*(1+k1*r^2+k2*r^4+k3*r^6), where r = pixel distance from normal pixel (Nx, Ny).