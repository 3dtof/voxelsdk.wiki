In any typical image sensor, it is common to expect a leakage of charge between adjacent pixels. This is referred to as **cross-talk**. A depth camera has pixels for amplitude and phase interleaved. Thus, in a depth camera,  leakage of charge from phase pixels to amplitude pixels and vice versa, can also be expected. This can lead to errors in distance measurement because of higher luminance and also errors in amplitude due to higher phase/distance.

## Characterization of cross-talk
It is important to note here that cross-talk behaviour is characteristic to sensor design including layout. As long as the layout of sensor is uniform, the cross-talk behaviour will be the same for all pixels. So, if we estimate the cross-talk behaviour at some arbitrary (non-boundary) point, then the same will hold true for all pixels.

Since pixels are inherently rectangular charge leakage can be expected to be strongly along the sides and weakly along the corners. For instance, see the image below where only the center pixel is meant to hold charge but owing to leakage the adjacent pixels are also active.

![Cross talk demonstration](http://3dtof.github.io/voxelsdk-doc/svgs/cross-talk.svg)

In order to correct cross-talk, the generated 2D array of values needs to be post-processed by convolving it with a 2D filter. From the above image it is clear that the filter can be expected to have significant coefficients at center and at four edges but not at the corners.

## Method to estimate cross-talk

