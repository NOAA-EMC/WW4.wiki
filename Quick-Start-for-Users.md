<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/WW4_banner.jpg" alt="WW4 banner" height="100">
</p>

# WW4 Quick Start Guide (for users) 

## Getting the code

Even before WW4 is a mature wave model, you can download the present code from GitHub, by making your own local clone from the repository.

   * `git clone https://github.com/NOAA-EMC/WW4`

Once there is a stable public release, and you are interested in using rather than developing the model, we recommend that you clone the most recent public release.

   * `git clone -b <version> https://github.com/NOAA-EMC/WW4`

Where `<version>` is the version number of the public release. Previous versions of WAVEWATCH provided an installation option using a single `tar` file. At this time we are not sure if we will provide that service for WW4, as we consider the `tar` distribution to be outdate technology.

## Get external libraries

We intend to lean heavily on well-supported community libraries for WW4, moving away from more traditional locally supported  libraries from operational centers. Under consideration are `Kokkos`, `NetCDF`, `GRIB`, `Zarr`, and `YAML` libraries. 
Following common practice in operations, we will use formal releases of these libraries only. Tentatively, we intend to keep local copies of these libraries to assure that library use does not interfere with off-line work on WW4.

## Using a preset configuration of WW4

If you want to use a preset configuration named `<PRESET>` of WW4 by using a `ww4_compile_config.<PRESET>.yml` configuration from the `templates` directory, you can compile  WW4 with a single command run from the root directory of your clone as

`./tools/ww4_compile –preset <PRESET>`

Check the [templates](https://github.com/NOAA-EMC/WW4/tree/develop/templates) directory for available preset configurations.

## Set up your model environment interactively

If you are working on the WW4 code, you may want to set the compile environment interactively. To do this, go to the root directory of your clone and start the interactive setup of WW4 by running

` ./tools/ww4_setup`

which will attempt to set up the environment including compilers and compile options. After this command has been run once, the tools directory will be added to the search path in your default shell script setup, and the tool can be called without providing a directory path.

## Compile the code interactively

After the setup of WW4 is completed, the code can be compiled interactively by running

` ./tools/ww4_compile`

For compile options see the the [README](/NOAA-EMC/WW4/blob/develop/tools/README.md) file in the [WW4 Tools Directory](https://github.com/NOAA-EMC/WW4/tree/develop/tools).


## And the some ....

We will be regularly updating the [FAQs page](FAQ) with answers to common questions.

For information on contributing to WW4, please see the [Contributing to WW4](Contributing) page.

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/ncep_logo.gif" alt="NCEP Logo" height="50" width="75"> 
 </p>