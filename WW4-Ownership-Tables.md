<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/WW4_banner.jpg" alt="WW4 banner" height="100">
</p>

[//]: # (***************************************************** )
[//]: # (*** EMBEDDED COMMENTS FOR DEVELOPERS OF THIS PAGE *** )
[//]: # (***************************************************** )
[//]: # ( )
[//]: # (Hendrik is maintaining the authoritative version of these tables in a google sheets)
[//]: # (    The title of the google sheet is <WW4 ownership data> )
[//]: # (    The location is https://docs.google.com/spreadsheets/d/1wCXl_ZQMO2i-t6TAirV2PrZlHwkh4Wc4VlG6XaVh08Y/edit?gid=0#gid=0)
[//]: # ( )
[//]: # (We are using the https://tabletomarkdown.com/convert-spreadsheet-to-markdown/ tool to create markdown text from google sheets)
[//]: # ( )
[//]: # (***************************************************** )
[//]: # (***           END OF EMBEDDED COMMENTS            *** )
[//]: # (***************************************************** )

# Welcome to the WW4<sup>TM</sup> Ownership Tables page

<p align="right">
Database version 1.0.1  dated March 12, 2026
</p>

This page documents the ownership of code  is  WW4. At these initial stages of development of WW4 the tables below only point to code and its ownership. When appropriate, the relationship of code to compile time and run time options will be added.

Note that most of the files here are C++ files, meaning that there will be a header (.hpp) file in the `include` directory, and a source code file in the `src` directory. The tables will show only the core name of the source code file without the corresponding C++ file name extension.

This page consists of several parts

- [A: Main programs](#a-main-programs)
- [B: Core WW4 code](#b-core-ww4-code)
- [C: Placeholder](#c-placeholder)
- [X: Service routines](#x-service-routines)

## A: Main programs

These are the main programs that allow you to run WW4 as a stand-alone program, as well as consolidate pre- and post-processing programs.

At the present stage of development of WW4 this is a placeholder only.

## B: Core WW4 code

These are the core subroutines that make up WW4, and that can be integrated into a stand-alone program (see previous section), or can be called directly in coupled modeling systems.

At the present stage of development of WW4 this is a placeholder only.

## C: Placeholder

This is a landing spot for groups of routines, for instance routines focusing on a specific type of IO.

At the present stage of development of WW4 this is a placeholder only.

## X: Service routines

This last section of this wiki page covers the general service routines of WW4. You can find these files in the directories called `ww4_utils`

| file            | content                                                                                                                                                    | owner | POC            |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | -------------- |
| memory_utils    | A single routine to track current memory use of a program. Note that the present code is set up for Linux only.                                            | NWS   | Hendrik Tolman |
| time_management | A set of routines managing data and time, as well as various calendar options. It also incudes routine to capture model run time and present date and ime. | NWS   | Hendrik Tolman |

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/ncep_logo.gif" alt="NCEP Logo" height="50" width="75"> 
 </p>