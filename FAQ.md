# Frequently Asked Questions

1. [I get an error `sh: <command>: command not found`!](#i-get-an-error-sh-command-command-not-found)
2. [Why not use IMOD `batchruntomo`?](#why-not-use-imod-batchruntomo)

#### I get an error `sh: <command>: command not found`!
tomoauto depends on several other software packages and one of these is either not installed or the path to the executables is not in your `PATH` environment variable. Please refer to the specific software package documentation in question to make sure that it is installed and configured correctly.

#### Why not use IMOD `batchruntomo`?
You totally should, I wrote tomoauto 5 years ago long before batchruntomo was around, and it's just worked in our group since then, and I haven't wanted to spend the time to migrate. 

One benefit of tomoauto over batchruntomo is the ability to use other software packages outside of IMOD, and the default global values in tomoauto seem to be a good jumping off point without you having to write a directive file yourself, but besides that I recommend you use batchruntomo. I'm just partial to my own stuff and too stubborn to throw away all of the time I spent developing tomoauto ;)