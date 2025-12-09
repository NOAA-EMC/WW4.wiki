<p align="center">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/WW4_banner.jpg" alt="WW4 banner" height="100">
</p>

# Ownership in WAVEWATCH IV

WAVEWATCH is a fairly complex modeling system with many contributors. Many of the contributions represent specialized physical and numerical approaches that are generally best understood by their original developers, and may be less transparent for general software engineers (even with good documentation). To keep such a system viable and vibrant, WW4 uses an ownership principle for contributions. In this context ownership refers to contributors to WW4 taking the responsibility for maintenance of the code they contribute. With this meaning of ownership, ownership is consistent with open-source and open-science development. In WW4, the ownership principle is formalized in the following way.

 - For each building block of WW4, a unique “owner” is identified.
 - When new code, tools, or options are submitted to WW4, the submitter tentatively identified as the code owner.
 - The owner is responsible for any issues with their code, in particular for bugs, porting to new hardware and compilers, and for general support of the code. The latter may include questions from users about this code or data, and issues identified with this code or data.
 - Ownership can be transferred, either by mutual agreement, or if existing users and developers want to retain pieces of WW4 for which the original owner is no longer available (see next point).
 - If an owner can no longer be identified, the corresponding part of the code may be removed from the model.
 - For this to work effectively, code owners for WW4 are expected to participate in regular WW4 code management meetings, which are tentatively organized by NWS.

To facilitate development of WW4 from WW3, the initial ownership data is based on model options, executable programs, and coupling interfaces. Creating such an initial mapping allows for straightforward management of what  will be ported from WW3 to WW4, by whom and when. In particular, only porting code with ownership facilitates effectively cleaning up obsolescent code in WW3. This mapping is documented in the [Ownership from WW3 to WW4](Ownership-from-WW3-to-WW4) page. We intend to keep this page around after WW4 reaches maturity, in particular to document the mapping from WW3 options to WW4 options.

<div align="center">
  <br>
*** PLACEHOLDER FOR INITIAL OWNERSHIP TABLE ***
  <br>
</div>

<br>
<br>

As the development of WW4 progresses, we will maintain a much more detailed ownership database for each individual file, lumping them in functional groups, and associating them with model options and core programs and library elements.

<div align="center">
  <br>
*** PLACEHOLDER FOR TARGET OWNERSHIP TABLE ***
  <br>
</div>

<div align="center">
  <br>
*** PLACEHOLDER note on automated code review messaging through github based on ownership ***
  <br>
</div>

# 
<p align="right">
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/noaa_logo.gif" alt="NOAA Logo" height="50" ; width="55">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/nws.jpg" alt="NWS Logo" height="50" width="50">  
  <img src="https://github.com/NOAA-EMC/WW4/wiki/images/ncep_logo.gif" alt="NCEP Logo" height="50" width="75"> 
 </p>