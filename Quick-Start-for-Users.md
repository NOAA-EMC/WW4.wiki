<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/WW4_banner.jpg" alt="WW4 banner" height="100">
</p>

# WW4 Quick Start Guide (for users) 

Note: the information presented in this wiki page is also available in the [README.md](https://github.com/NOAA-EMC/WW4/blob/develop/README.md) file in the root directory of the repository. Due to the nature of code management, it is likely that the information in the README.md file is the most up-to-date information available.








## Getting the code

Even before WW4 is a mature wave model, you can download the present code from GitHub, by making your own local clone from the repository.

   * `git clone https://github.com/NOAA-EMC/WW4 `

Once there is a stable public release, and you are interested in using rather than developing the model, we recommend that you clone the most recent public release.

   * `git clone -b <version> https://github.com/NOAA-EMC/WW4 `

Where `<version>` is the version number of the public release. Previous versions of WAVEWATCH provided an installation option using a single `tar` file. At this time we are not sure if we will provide that service for WW4, as we consider the `tar` distribution to be outdate technology.

## Get external libraries

WW4 uses submodules for community software packages. To install these, run 

   * `git submodule update --init --recursive`

Check the [README.md](https://github.com/NOAA-EMC/WW4/blob/develop/README.md) page in the root directory of the repository for more information on the community packages we use.

## Compile the code interactively

After you have made sure that `cmake` and your compilers are set up, the code can be compiled interactively by running the following two cmake commands

   * `cmake -B build`

   * `cmake --build build `

It is sometimes handy to clean-up the entire clone to enforce a full re-compilation, for instance when compiler options are changed. This can be achieved by running

   * `cmake --build build --target clean`

Check the [README.md](https://github.com/NOAA-EMC/WW4/blob/develop/README.md) page in the root directory of the repository for more information using cmake.

## And the some ....

We will be regularly updating the [FAQs page](FAQ) with answers to common questions.

For information on contributing to WW4, please see the [Contributing to WW4](Contributing) page.

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
 </p>