# Using tomoauto
This is a simple tutorial to help you quickly start automatically aligning and reconstructing tilt-series data.

### Getting the tutorial data
We are providing a single tilt-series of the *Shigella flexneri* type III secretion system as a tutorial dataset. It aligns well and is a best-case scenario when using tomoauto. We have plans in the future to upload two more tilt-series: one that aligns well after local configuration, and one that is not processable with tomoauto so that you can get a better idea of what to expect and problems to look for in your data.

1. First download the necessary data from [here](https://drive.google.com/folderview?id=0B1pZAe4ER4dSUFRYRGMxVXBkVzA&usp=sharing). It contains the tilt-series and the background noise files for you to see how well the automated use of IMOD's `ctfplotter` works.

### Installing tomoauto
There is a more in depth guide for installing tomoauto on the wiki [here](https://github.com/DustinMorado/tomoauto/wiki/Installation), but for completeness; you can simply run the following commands from a terminal in the directory in which you would like to install tomoauto (such as `~/opt`).

1.  `git clone https://github.com/DustinMorado/tomoauto.git`
2.  `cd tomoauto`
3.  `./install_tomoauto.sh`
4.  `source ./tomoauto_init.bash`

### Processing a tilt series with tomoauto
By default tomoauto is setup to use most of the defaults from the cryoSample.adoc system template included in IMOD. If you want to change any of these defaults please refer to the documentation for using local configuration files [here](https://github.com/DustinMorado/tomoauto/wiki/Configuration).

We are going to use the defaults for the tutorial data set. tomoauto is loosely modal in that you can split the processing into two distinct stages or run the whole processing from start to finish. It is recommended to split the processing into two stages; Alignment and Reconstruction. This is so that you can check the quality of the alignment before committing the disk space and computing time required for reconstruction. 

1. Change to directory with the downloaded tutorial tilt-series.
2. Make sure that you have IMOD installed and that you are able to run IMOD commands from the terminal.
3. To check the options and usage of tomoauto you can run `tomoauto --help` or `tomoauto -h`
4. Run the command `tomoauto --mode=align ShiWT15KJUN16B072.st 10`
5. Check the alignment visually or in the tomoauto log which contains all of the IMOD log files run.
6. Finalize the processing by running `tomoauto --mode=reconstruct ShiWT15KJUN16B072.st 10`