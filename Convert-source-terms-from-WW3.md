<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/WW4_banner.jpg" alt="WW4 banner" height="100">
</p>

## We are starting to convert source term code from WW3 to WW4. NWS and others are (tentatively) using the following procedures:

Note that this is the third version of the suggested transition workflow, updated December 7, 2026.

 - Create a single point version of the physics package as a C++ plug-in to WW3
    - Validate that the Fortran and C++ codes yield the same results in time and fetch limited growth tests in WW3
    - This needs to be a pure subroutine with all information that is needed passed in through the parameter list / interface.
    - No refactoring of the code at this time, as we want to use this as a reference back to WW3 in the WW4 code (see below)
- We are likely to find some bugs in WW3 as we work through translating code. Assess which bugs will need to be fixed in WW3 in general, and for consistency between WW3 and WW4 (we rather not port bugs).
- Move this code to WW4 without further integration in the model as a starting point of a code that has been validated before use in WW4.
- Build a 'legacy' driver around the single-point WW3 code as a first and reference integration of WW3 physics in WW4. This should include processing of physics options though the WW4 YAML approach. With the legacy source term versions WW4 should become a functional wave model for which we can transfer WW3 regression test as Level 4 WW4 functional tests in the CI-CD workflow.
- Use the legacy code as a starting point for the code optimized for WW4 by building the target source term code, starting from a (functional) duplicate of the legacy driver for the source term option considered. The refactoring to create an optimized code version for WW4 is intended to have the following steps
  - Duplicate the legacy version. Keep the legacy version for benchmarking efficiency improvements and code validity. Use the duplicate as a starting point for code refactoring.
  - Bring the one-point model into the main routine so that the code has all three loops (space, wavenumber, direction) in a single code for later optimization.
  - Refactor the one-point code for improved coherences and reduced software coupling. This should also address removing indirect addressing from most of the code.
  - Remove the on-point structure by re-organizing the loops.
  - Optimize WW4 (numerically) in realistic model layouts.

The table below shows the progress of the conversion of source terms from WW3 to WW4. You can also follow the progress in the [ASSESSMENT.MD](https://github.com/HendrikTolman-NOAA/WW3/blob/FT-WW3-C++-conversion-for-WW4/ASSESSMENT.md) page in Hendrik's Fortran to C++ conversion branch.

<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/Sources_WW3_to_WW4.jpg" alt="WW3 to WW4 sources conversion ">  
 </p>

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
 </p>