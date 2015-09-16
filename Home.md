# tomoauto wiki
Welcome! 

This wiki contains helpful information on how to install, setup, use and (hopefully and eventually) grok the tomoauto software package. There are pages on Installation, Configuration, Tutorials, API Documentation, and FAQ.

# What is tomoauto?
tomoauto is a wrapper-library and collection of scripts written in [Lua](http://lua.org) that coordinates a multitude of other software packages, targeted towards processing cryo-electron microscopy (Cryo-EM) and cryo-electron tomography (Cryo-ET) data, into a unified pipeline so that users can more easily create batch processing tasks and configure many packages in a simple manner.

# What software is used in tomoauto?
tomoauto currently supports these software packages:
* [IMOD](http://http://bio3d.colorado.edu/imod/)
* [tomo3d](https://sites.google.com/site/3demimageprocessing/tomo3d)
* [CTFFIND4](http://http://grigoriefflab.janelia.org/ctffind4)
* [MOTIONCORR](http://cryoem.ucsf.edu/software/software.html)
* [RAPTOR](http://fernandoamat.com/index.php?option=com_content&view=article&id=49:raptor&catid=38:bioimaging&Itemid=56) ( _as included in IMOD_ )
* [Protomo/i3](http://http://www.electrontomography.org) ( _Writing transform directive files_ ) *in progress*
* [Dynamo](https://dynamo.bioz.unibas.ch) ( _Writing initial subvolume tables_ ) *in progress*
* [Pytom](http://pytom.org/) ( _Writing template matching job scripts_ ) *in progress*

# License
tomoauto is an open-source project provided under the MIT license:
> Copyright (c) 2015 Dustin Reed Morado
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of
> this software and associated documentation files (the "Software"), to deal in
> the Software without restriction, including without limitation the rights to
> use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
> the Software, and to permit persons to whom the Software is furnished to do so,
> subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
> FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
> COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
> IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
> CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

