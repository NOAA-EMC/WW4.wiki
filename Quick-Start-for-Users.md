<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/WW4_banner.jpg" alt="WW4 banner" height="100">
</p>

# WW4 Quick Start Guide (for users) 

## Getting the code

Even before WW4 is a mature wave model, you can download the present code from GitHub, by making your own local clone from the repository.

   * `git clone https://github.com/NOAA-EMC/WW4 `

Once there is a stable public release, and you are interested in using rather than developing the model, we recommend that you clone the most recent public release.

   * `git clone -b <version> https://github.com/NOAA-EMC/WW4 `

Where `<version>` is the version number of the public release. Previous versions of WAVEWATCH provided an installation option using a single `tar` file. At this time we are not sure if we will provide that service for WW4, as we consider the `tar` distribution to be outdate technology.

## Get external libraries

We intend to lean heavily on well-supported community libraries for WW4, moving away from more traditional locally supported  libraries from operational centers. Under consideration are `Kokkos`, `NetCDF`, `GRIB`, `Zarr`, and `YAML` libraries. 
Following common practice in operations, we will use formal releases of these libraries only. Tentatively, we intend to keep local copies of these libraries to assure that library use does not interfere with off-line work on WW4.

## Using a preset configuration of WW4

One WW4 is mature, we will provide one-line options to compile WW4 in an established configuration. For now, we are keeping things simple by directly using CMake after an initial WW4 setup (see below)

## Set up your model environment interactively

To set up the compile environment interactively, go to the root directory of your clone and start the interactive setup of WW4 by running

` ./tools/ww4_setup `

which will attempt to set up the environment including compilers and compile options. After this command has been run once, the tools directory will be added to the search path in your default shell script setup, and the tool can be called without providing a directory path.

## Compile the code interactively

After the setup of WW4 is completed, the code can be compiled interactively by running the following two cmake commands

`cmake -B build`

`cmake --build build `

## Cleaning up the repo

It is sometimes handy te clean-up the entire clone to enforce a full re-compilation, for instance when compiler options are changed. This can be achieved by running

`cmake --build build --target clean`

## And the some ....

We will be regularly updating the [FAQs page](FAQ) with answers to common questions.

For information on contributing to WW4, please see the [Contributing to WW4](Contributing) page.

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/ncep_logo.gif" alt="NCEP Logo" height="50" width="75"> 
 </p>