In any typical image sensor, it is common to expect a leakage of charge between adjacent pixels. This is referred to as **cross-talk**. A depth camera has pixels for amplitude and phase interleaved. Thus, in a depth camera,  leakage of charge from phase pixels to amplitude pixels and vice versa, can also be expected. This can lead to errors in distance measurement because of higher luminance and also errors in amplitude due to higher phase/distance.

## Characterization of cross-talk
It is important to note here that cross-talk behaviour is characteristic to sensor design including layout. As long as the layout of sensor is uniform, the cross-talk behaviour will be the same for all pixels. So, if we estimate the cross-talk behaviour at some arbitrary (non-boundary) point, then the same will hold true for all pixels.

Since pixels are inherently rectangular charge leakage can be expected to be strong along the sides and weak along the corners. For instance, see the image below where only the center pixel is meant to hold charge but owing to leakage the adjacent pixels are also active.

![Cross talk demonstration](http://3dtof.github.io/voxelsdk-doc/svgs/cross-talk.svg)

In order to correct cross-talk, the generated 2D array of values needs to be post-processed by convolving it with a 2D filter. From the above image it is clear that the filter can be expected to have significant coefficients at center and at four edges but not at the corners.

## Method to estimate cross-talk
Assuming that the 2D array of sensors is uniform, the simplest way to estimate cross-talk would be generate an impulse in amplitude by a pointed source. Since most of the ToF sensor boards inherently have either an LED or laser, one can use that with a mirror to generated an impulse in amplitude. The steps in detail are as follows:

1. Project a pointed source into the sensor (with mirror if from the same board) and hold it and sensor steady.
2. Capture amplitude and phase for a sufficiently large number of frames and take complex average per pixel. Amplitude along with phase can be treated as a complex number - ![](http://mathurl.com/render.cgi?%5Cinlinemode%20c_%7Bx%2C%20y%7D%20%3D%20a_%7Bx%2C%20y%7D%20e%5E%7B%5Cleft%28j%5Cfrac%7Bp_%7Bx%2C%20y%7D%7D%7Bp_m%7D%5Cright%29%7D%5Cnocache), where ![](http://mathurl.com/render.cgi?%5Cinlinemode%20a_%7Bx%2C%20y%7D%5Cnocache) and ![](http://mathurl.com/render.cgi?%5Cinlinemode%20p_%7Bx%2C%20y%7D%5Cnocache) are the amplitude and phase at pixel (x, y), and ![](http://mathurl.com/render.cgi?%5Cinlinemode%20p_m%5Cnocache) is the maximum phase value for any pixel. 
3. Extract impulse response using the complex per pixel average.
4. Compute cross-talk as multiplicative inverse (in frequency domain) of the impulse response.

Steps 3 and 4 are detailed below.

### Extraction of impulse response

### Computation of cross-talk from impulse response
