Voxel SDK configuration files are of three types -

1. Main configuration file
2. Camera profile configuration file
3. DML file

All configuration files are with an extension of ".conf". The format of a configuration file is same as the [INI file format](https://en.wikipedia.org/wiki/INI_file), with notable exceptions being

* Comments begin with '#' and not ';'
* Double-quoted values are not supported. However, spaces in values are supported without double quotes.

# Main Configuration File
This consists of top level information for starting up a board such as DML file name, firmware file name (if any), etc. The name of this file is expected to exactly match the name assigned by the C++ class which handles this board. For instance, TintinCDK board has "TintinCDKCamera" as the assigned name in its C++ class, and its main configuration file is named as "TintinCDKCamera.conf". We provide a typical configuration here for reference.
## TintinCDKCamera.conf
```ini
[core]
dml = OPT9221.dml
camera_profiles = TintinCDKCameraShortRange.conf, TintinCDKCameraLongRange.conf, TintinCDKCameraHighAmbient.conf, TintinCDKCameraNoCalibration.conf
default_profile = 129

[observed_params]
tsensor = refresh:5; valid:0-50
tillum = refresh:5; valid:0-40
comp_fb_error_cnt = 
illum_fb_error_cnt =
illum_current = refresh:2
```
Here, the section 'core' consists of important information about

1. Camera profiles supported by this depth camera. This is via the key 'camera_profiles'.
2. Default camera profile is specified via ID of the required camera profile.
3. DML file name via 'dml' key.

The main configuration may consist of other keys and sections too which are board specific.

The 'observed_params' section is primarily for the benefit for voxel-viewer, which uses this information to periodically monitor some of the key parameters and checks for their validity. The format of this section is as follows.

1. Key name is to match exactly the name of the parameter to be monitor.
2. Value is a semi-colon separated list of settings for monitoring. Each setting is a colon separated key-value pair. Supported settings are as follows. Note that all these settings are optional.
  1. 'refresh' with value being number of seconds. This is used to set the refresh rate for the parameter. Default value is voxel-viewer dependent.
  2. 'valid' with value being two hyphen separated numbers. This represents valid range of numbers. Typically this is used to notify user when parameter value falls outside this range. If not specified, all values of the parameter are treated to be valid.

# Camera Profile Configuration File
A camera profile defines various calibrations and parameter values to be used for running a depth camera. This is a handy of choosing various modes of operation for a depth camera. For instance, a camera profile could be defined for short range of operation of a depth camera, while another one for long range. Similarly, indoor or outdoor, etc.

> A camera profile is active and usable only when its file name is given in 'camera_profiles' key of 'core' section in the main configuration file.

The format of this flexible to support variety of possible profiles. A typical configuration is presented below.
## TintinCDKCameraTest.conf
```ini
[global]
id = 132
name = Test
parent = 128

[defining_params]
unambiguous_range = 4
mix_volt = 1500
frame_rate = 60.0005989075
sub_frame_cnt_max = 2
quad_cnt_max = 6
illum_power_percentage = 55
intg_time = 8
delay_fb_corr_mode = 0
delay_fb_dc_corr_mode = 0

[calib]
phasecorrection = file:TintinCDKCameraTestPhaseOffset.bin
freq_corr_at = 48.0
freq_corr = 1.0
y_filt_coeff_f1 = (0.0, 0.0)
y_filt_coeff_f2 = (0.00214443594081, -0.00121685363254)
x_filt_coeff_f1 = (-0.0864171865186, -0.139859288441)
x_filt_coeff_f2 = (-0.0236936146941, -0.0143845108448)
phase_lin_coeff1 = 200 372 544 715 887 1059 1231 1426 1636 1847 2058 2269 2479 2687 2882 3078
phase_lin_coeff0 = 100 404 709 1013 1318 1622 1927 2231 2536 2840 3145 3449 3754 4000 4000 4000
phase_lin_corr_period = 2
calib_prec = 0
coeff_sensor_1 = 199
coeff_illum_1 = 0
disable_temp_corr = False
actual_distance = 0.3
disable_phase_corr = False
tsensor_calib = 51
tillum_calib = 38
phase_corr_2 = -1975
phase_corr_1 = -1563
```
This consists of four possible sections

1. **global** section. This defines top-level key-values which specify the camera profile. These are -
  1. **id** - This is an integer between 1 and 254, which uniquely identifies a camera profile. Here the range 1 to 127, is reserved for hardware camera profiles (stored in depth camera hardware) and 128 to 254 is used for software camera profiles (stored in host system which is running the SDK).
  2. **parent** - This represents the camera profile which is treated as parent to this camera profile. This applies specifically to the 'calib' section (calibration section) of camera profile. If a particular key requested in 'calib' section is not present in the current camera profile, then it is attempted to be fetched for its parent. Thus, it is possible to defining camera profiles which change only a few calibration parameters and refer to the rest from its parent. 
    1. Parent profiles can be cascaded, that is, parent camera profile can also have a parent.
    2. 'parent' is optional, that is, you can have camera profiles without any parent camera profile.
  3. **name** - This specifies user readable name for the camera profile.

2. **defining_params** section. This contains a set of parameter names and its values which identify this camera profile. In other words, the calibrations defined in this camera profiles are valid only when these defining parameters have the values mentioned in this section. This set of parameters could vary with different chipsets and boards.

3. **params** section. This is an optional section which contains a list of parameters which are to be applied when this particular camera profile is selected.

4. **calib** section. This is the main section which consists of various calibration parameters for achieving correct streaming data under the conditions meant for this camera profile (that is, short range/long range, etc.). The key-values specified in this section, could vary with what types of calibrations are supported by the current depth camera. 
  1. Most of these parameters correspond to real parameters of the depth camera, except for those which multiple values such as 'y_filt_coeff_f1', 'phase_lin_coeff0'. In those multi-valued cases, internally they would map to multiple 'actual' parameters in a natural way. For instance, the pair value (complex number) for 'y_filt_coeff_f1' maps to values for 'filt_coeff_y_re_f1' and 'filt_coeff_y_im_f1'. 
  2. This section also supports parameters with values as file names. Such values need to begin with 'file:'. The file specified here should be placed in configuration directory itself. Example: See 'phasecorrection' in the above example.
  3. Per-pixel phase offset correction is specified in a '.bin' file with key-value in camera profile as mentioned above. Note that this has to be generated without any binning or ROI (region-of-interest) enabled. The format of the '.bin' file is as follows.
```
1. 2-bytes -- unsigned short integer for 'rows'
2. 2-bytes -- unsigned short integer for 'columns'
3. 2-bytes (Bit field) 
  ||---- 12-bits RESERVED ----||4-bits for dealiased phase mask used while calibrating||
4. Row-ordered per-pixel phase offsets as signed short integers (16-bit)
```

[[Voxel CLI]] which is the command-line tool for Voxel SDK, consists of a set of commands to handle camera profiles. Please have a look at the "Camera Profile Handling" section shown when you type 'help' in the VoxelCLI prompt. Apart from that, Voxel SDK consists of a test tool '[[CameraSystemConfigTest Tool]]' which can be used to manipulate from command-line again, these camera profiles for a depth camera.

# DML file
DML file which follows XML syntax, is a way by which all parameters valid for a depth camera are specified.