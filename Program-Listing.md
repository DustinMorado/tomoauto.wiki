tomoauto executables are written in Lua and care has been taken to make sure code is written to be read and is also well commented so if you want more information than what is found here please refer to the source code.

* [align_dose_fractioned](#align_dose_fractioned)
* [dose_fractioned_to_stack](#dose_fractioned_to_stack)
* [fix_montage_stack](#fix_montage_stack)
* [generate_command_files](#generate_command_files)
* [get_tilt_angles](#get_tilt_angles)

#### align_dose_fractioned
Use IMOD `xfalign` to align dose-fractionated subframes

**Usage: `align_dose_fractioned [OPTIONS] INPUT.mrc OUTPUT.mrc`**

*Options*
* `-L, --local-configuration=CONFIG`
    * Use `CONFIG` as a local configuration file to override default program values.  

#### dose_fractioned_to_stack
Use MOTIONCORR `dosefgpu_driftcorr` corrected subframes and make a new corrected tilt-series with full extended header.

**Usage: `dose_fractioned_to_stack [OPTIONS] INPUT.st [OUTPUT.mrc]`**

*Options*
* `-m, --mdoc=MDOC_FILE`
    * Use `MDOC_FILE` as the mdoc file for the original tiltseries as opposed to the default.
* `-M, --MOTIONCORR`
    * Run MOTIONCORR for each raw subframe to motion correct if it had not been done before hand.
* `-L, --local-configuration=CONFIG`
    * Use `CONFIG` as a local configuration file to override default program values.

#### fix_montage_stack
Sometimes you may find that a tilt-series collected by SerialEM inappropriately contains montage piece coordinates which makes it not display correctly in `3dmod`. This function removes the piece coordinates from the extended header and header so the file displays correctly. Note that in later versions of IMOD you can also use the `-FixExtra` option of `alterheader` to do the same thing.

**Usage: `fix_montage_stack INPUT.st [OUTPUT.st]`**

#### get_tilt_angles
Get the tilt angles from the extended header or mdoc file for a tilt-series. Angles are written to file if output file is given or by default to stdout. 

**Usage: `get_tilt_angles [OPTIONS] INPUT.st [OUTPUT.st]`**

*Options*
* `-m, --mdoc=MDOC_FILE`
    * Use `MDOC_FILE` as the mdoc file for the original tiltseries as opposed to the default.