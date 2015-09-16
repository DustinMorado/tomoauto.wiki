# Program descriptions for executables included in tomoauto

tomoauto executables are written in Lua and care has been taken to make sure code is written to be read and is also well commented so if you want more information than what is found here please refer to the source code.

* [align_dose_fractioned](#align_dose_fractioned)

### align_dose_fractioned
Use IMOD `xfalign` to align dose-fractionated subframes

**Usage: `align_dose_fractioned [--local-configuration | -L CONFIG] INPUT.mrc OUTPUT.mrc`**

*Options*
* --local-configuration, -L
    * Use `CONFIG` as a local configuration file to override default program values.  