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