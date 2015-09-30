# Installing tomoauto
Installing tomoauto itself is easy, but it has a large number of dependencies namely, all of the software packages used in tomoauto must be installed on the system and the executables should be in the users `PATH` environment variable. Please refer to each package's website and documentation to see how to install each correctly on your system.

1. Get tomoauto by downloading a zip of the current master branch [here](https://github.com/DustinMorado/tomoauto) or preferably clone the full git repository by executing the following command in a terminal while in the directory where you want to install tomoauto.

        $ git clone https://github.com/DustinMorado/tomoauto.git

    [ _Note: You may have to run the above command with root privileges to install in system-wide directories._ ]
    
2. Change into the newly created tomoauto directory and execute the `install_tomoauto.sh` script (of course you checked that it doesn't do anything evil right?) This script compiles a copy of Lua 5.3 and LuaFileSystem local to the tomoauto directory as well as installing the libraries and commands included in the tomoauto `src` directory to their appropriate locations, and finally generates a script to be sourced to set the correct shell environment variables to use tomoauto.

        $ cd tomoauto
        $ ./install_tomoauto.sh

3. To use tomoauto, first make sure that all of the necessary software packages have been setup and are in your command path and then source the tomoauto initialization script. Afterwards check that everything works by executing the command `itomoauto` and verifying you get an interactive Lua session prompt. Exit the session by `Ctrl-C` or typing `os.exit()` at the interactive prompt.

        $ itomoauto
        Lua 5.3.0  Copyright (C) 1994-2015 Lua.org, PUC-Rio
        > os.exit()

4. Configure the global defaults for tomoauto by editing the files in `lib/lua/5.3/tomoauto/settings`. Some important fields will vary from the defaults set here namely, microscope voltage and spherical aberration, what programs are used for CTF estimation and reconstruction, and location of CTF background micrographs if using IMOD to handle CTF estimation with `ctfplotter`. See the Configuration page in the wiki for more on global and local configuration for tomoauto.

        $ vim lib/lua/5.3/tomoauto/settings/*.lua 

    ( _You do use vim right?_ )