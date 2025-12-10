<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/WW4_banner.jpg" alt="WW4 banner" height="100">
</p>

# Mapping WW3<sup>®</sup> to WW4<sup>TM</sup> (from ownership perspective)

This page documents the ownership of options and tools from WW3 and how they map to WW4. This mapping is performed to help the development of WW4, in particular with respect to removing obsolete code and to consolidate tools. This page will be retained after the development of WW4 is reasonably mature in order to document for users where WW3 capabilities can or cannot be found, and what is not protected from WW3 to WW4. This page consists of two parts

- [A: Model Options](#a-model-options-switches)
- [B: Low Level Tools](#b-low-;eve;-tools)

## A: Model Options (switches)

This section maps options (“switches”) from WW3 to their intended landing place in WW4. The starting point are the switches documented in Section 5.8 of the [WAVEWATCH III<sup>&reg;</sup> Manual v6.0.7](files/manual.pdf) (Download Only). The tables of switches below require exactly one selection in WW3, unless specified differently.

[//]: # (We will be maintaining the authoritative version of these tables in a google sheets)
[//]: # (Provide updates to the tables to the code managers rather than edit them here)
[//]: # (Using Table to Markdown google tool to create markdown text)

### A.1 Machine dependent code:
These switches are a holdover from much older versions of WW3 that were effectively obsolete and become even more so as we transition away from Fortran.

| switch | WW3                                                                                  | owner     | POC           | WW4      |
| ------ | ------------------------------------------------------------------------------------ | --------- | ------------- | -------- |
| F90    | FORTRAN-90 style date and time capturing and program abort.                          | Core Team | Code Managers | Obsolete |
| DUM    | Dummy to be used if WAVEWATCH III is to be installed on previously untried hardware. | Core Team | Code Managers | Obsolete |

### A.2 Hardware Model and Parallel Approach:
These two sets of “overlapping” switches are becoming obsolete by always compiling the code with MPI and only activating this as needed, and as MPI has historically become the only parallel technology used in WW3 (no option selection needed).

#### Memory Model
| switch | WW3                      | owner     | POC           | WW4      |
| ------ | ------------------------ | --------- | ------------- | -------- |
| SHRD   | Shared memory model      | Core Team | Code Managers | Obsolete |
| DIST   | Distributed memory model | Core Team | Code Managers | Obsolete |

#### Message Passing Approach
| switch | WW3                                     | owner     | POC           | WW4      |
| ------ | --------------------------------------- | --------- | ------------- | -------- |
| SHRD   | Shared memory model, no message passing | Core Team | Code Managers | Obsolete |
| MPI    | Message Passing Interface (MPI)         | Core Team | Code Managers | Obsolete |



<br>
<br>
<br>
<br>

## B: Low Level Tools

The tools considered here are the code to run a stand-alone model and process its in and output, not more complicated tools such as grid generation or decomposition. Initial information will be provided as Phase III of the WW4 project progresses.

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/ncep_logo.gif" alt="NCEP Logo" height="50" width="75"> 
 </p>