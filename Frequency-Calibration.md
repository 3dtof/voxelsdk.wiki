Frequency calibration is needed to correct any errors in modulation frequencies. The error in modulation frequency is expected to a constant factor which can be easily computed as follows:

1. Measure the actual frequency of signal fed to illumination source. Let it be 'fm'.
2. Let expected frequency be 'fe'.
3. Then, correction factor = fm/fe.

In order to set frequency calibration in a camera profile, set the following in its 'calib' section:

```conf
freq_corr = fm/fe
freq_corr_at = fe
```