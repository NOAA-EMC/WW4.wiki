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
Database version 1.2.0 dated October 16, 2026
</p>

This page documents the ownership of code  is  WW4. At these initial stages of development of WW4 the tables below only point to code and its ownership. When appropriate, the relationship of code to compile time and run time options will be added.

Note that most of the files here are C++ files, meaning that there will be a header (.h) and source (.cpp) files. The tables will show only the core name of the source code file without the corresponding C++ file name extension.

This page consists of several parts

- [A: Main programs](#a-main-programs)
- [B: Core WW4 code](#b-core-ww4-code)
- [C: Core solver routines](#c-core-solver-routines)
- [D: Core source term routines](#d-core-source-term-routines)

- [X: Service routines](#x-service-routines)

## A: Main programs

These are the main program that allows you to run WW4 as a stand-alone program. Other auxiliary programs are likely to follow. You can find these files in the directories called `src/ww4_progs

| file            | content                         | owner | POC            |
| --------------- | ------------------------------- | ----- | -------------- |
| ww4_stand_alone | Stand-alone WW4 wind wave model | NWS   | Hendrik Tolman |

## B: Core WW4 code

These are the core subroutines that make up WW4, and that can be integrated into a stand-alone program (see previous section), or can be called directly in coupled modeling systems. You can find these files in the directory `src/ww4_core` or `src/ww4_core/source_terms`

| file                     | content                                            | owner | POC            |
| ------------------------ | -------------------------------------------------- | ----- | -------------- |
| w4core_init              | WW4 Initialization routine                         | NWS   | Hendrik Tolman |
| w4core_wave              | WW4 time stepping routine                          | NWS   | Hendrik Tolman |
| w4core_finalize          | WW4 finalization routine                           | NWS   | Hendrik Tolman |
|                          |                                                    |       |                |
| scheme_factory           | Set up Factory Schemes for processing user options | NWS   | Hendrik Tolman |
| solver.h                 | Define general solver interface                    | NWS   | Hendrik Tolman |
| wave_model_solver        | Top level solver interface code and header         | NWS   | Hendrik Tolman |
|                          |                                                    |       |                |
| source_term.h            | Define general source term interface               | NWS   | Hendrik Tolman |
| compute_all_source_terms | Top- level source term computation code and header | NWS   | Hendrik Tolman |

## C: Core solver routines

These are sets of core routines that under the routines in Section B. You can find these files/directories in the directory `src/ww4_core`

| file                           | content                          | owner         | POC                  |
| ------------------------------ | -------------------------------- | ------------- | -------------------- |
| solver_UQ/ (directory)         | Regular grid with UQ scheme code | NWS           | Hendrik Tolman       |
| solver_triangular/ (directory) | Triangular grid codes            | TBD           | Hendrik for template |
| solver_SMC/ (directory)        | SMC grid and solver code         | UK Met Office | Jian-Guo Li          |

## D: Core source term routines

These are sets of core routines that under the routines in Section B. All entries point to directories in `src/ww4_core/source_terms`

| file                  | content                         | owner       | POC                  |
| --------------------- | ------------------------------- | ----------- | -------------------- |
| source_terms/ww4_LN1/ | Linear input source term option | placeholder | Hendrik for template |
|                       |                                 |             |                      |
| source_terms/ww4_ST1/ | Input and Dissipation option    | placeholder | Hendrik for template |
| source_terms/ww4_ST2/ | Input and Dissipation option    | placeholder | Hendrik for template |
| source_terms/ww4_ST4/ | Input and Dissipation option    | placeholder | Hendrik for template |
| source_terms/ww4_ST6/ | Input and Dissipation option    | placeholder | Hendrik for template |
|                       |                                 |             |                      |
| source_terms/ww4_NL1/ | Nonlinear Interaction option    | placeholder | Hendrik for template |
| source_terms/ww4_NL2/ | Nonlinear Interaction option    | placeholder | Hendrik for template |
| source_terms/ww4_NL3/ | Nonlinear Interaction option    | placeholder | Hendrik for template |
|                       |                                 |             |                      |
| source_terms/ww4_BT1/ | Wave-bottom interaction option  | placeholder | Hendrik for template |
| source_terms/ww4_BT4/ | Wave-bottom interaction option  | placeholder | Hendrik for template |

## X: Service routines

This last section of this wiki page covers the general service routines of WW4. You can find these files in the directories called `src/ww4_utils`

| file                  | content                                                                                                                                                     | owner | POC            |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | -------------- |
| memory_utils          | Routines to track current memory use of a program. Note that the present code is set up for Linux only.                                                     | NWS   | Hendrik Tolman |
| time_management       | A set of routines managing data and time, as well as various calendar options. It also includes routine to capture model run time and present date and ime. | NWS   | Hendrik Tolman |
| ww4_constants.h       | Define physical constants in a centralized place (.h file only).                                                                                            | NWS   | Hendrik Tolman |
| ww4_input_utils       | Provides the basic logic for updating input for WW4.                                                                                                        | NWS   | Hendrik Tolman |
| ww4_logfile           | Processing of ww4_log.txt lof file                                                                                                                          | NWS   | Hendrik Tolman |
| ww4_output_utils      | Provides the basic logic for updating output for WW4.                                                                                                       | NWS   | Hendrik Tolman |
| ww4_run_config        | Processing of YAML file that definfes the general run time model configurations.                                                                            | NWS   | Hendrik Tolman |
| ww4_service           | General servoce soutines                                                                                                                                    | NWS   | Hendrik Tolman |
| ww3_standalone_config | Processing of YAML file that definfes additional input for the standalone wave model.                                                                       | NWS   | Hendrik Tolman |
| ww4_std_out           | Processing of WW4 standard output                                                                                                                           | NWS   | Hendrik Tolman |

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
 </p>