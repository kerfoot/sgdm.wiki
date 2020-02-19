> [Wiki](https://github.com/kerfoot/sgdm) ▸ **The Need for a Slocum Glider Data Model**

A long time ago in a galaxy far far away, the primary development goal for the [Webb Research Corporation Slocum](http://www.teledynemarine.com/slocum-glider) glider team was to make sure that clients were able to throw a glider in the ocean, let it swim around for a while, collect data, and recover it. The focus was on ensuring prospective clients that the $150K investment was worthwhile, but came at the expense of designing a data model that would allow oceanographers to collect, manage, process and distribute the collected data sets to the atmospheric and ocean modeling community...

Over the last 20+ years, a large number of public, private and government oceanographic institutions have committed tens (hundreds?) of millions of dollars to prove prove the viability of the Slocum glider platform. A large suite of sensors have been integrated into the glider payloads by numerous instrumentation companies, resulting in a highly cost-effective and configurable ocean exploration platform. Slocum gliders are now the most widely used ocean glider variant providing real-time and delayed-mode physical, biological and chemical observations in the world's oceans.

While money has continued to flow to both [TWRC]() and the associated instrumentation companies as a result of these efforts, scientists and data providers have seen very little return on this investment, in terms of data quality, management and accessibility. As a result of this, the onus has been squarley placed on the shoulders of the glider operators to develop customized tools for the parsing, processing, quality control, data storage and data distribution. Notable examples include:

+ [SOCIB glider_toolbox](https://github.com/socib/glider_toolbox)
+ [EGO Glider Processing](https://www.seanoe.org/data/00343/45402/)
+ [ANFOG Gliderscope](http://imos.org.au/gliderscope/)

Each of these toolboxes provides some type of more formalized data model for the Slocum glider, but the larger issue of a standards-based Slocum glider data model remains. The individual data models used in these community toolboxes are programming language specific, not fully self-describing and were implemented to serve a specific purpose. 

One of the more promising toolboxes to emerge, the [SOCCO GliderTools](https://gitlab.com/socco/GliderTools) has embraced the [NetCDF data model](https://www.unidata.ucar.edu/software/netcdf/) to provide a data model that is completely self-describing and self-contained.  The toolbox is python package that uses the [pandas](https://pandas.pydata.org/) and [xarray](http://xarray.pydata.org/en/stable/) libraries to represent glider data as a NetCDF-like base data model for processing glider data through varying levels of quality control and the calculation of derived parameters, all while recording the processing steps and adding additional metadata to the underlying data measured by the glider.  This toolbox is a big step forward in glider data processing.

Unfortunately for Slocum glider operators, the [SOCCO GliderTools](https://gitlab.com/socco/GliderTools) toolbox was developed for the Seaglider and much of the metadata stored in this data model comes from the source NetCDF files written by the Seaglider basestation.

The current Slocum glider data model is nothing more than a bunch of tabular ASCII data files with header lines prepended to the file.  Some drawbacks of this data file/model approach include:

+ Parsing required and largely language specific
+ Awkward/cryptic names for variables/sensors
+ Poorly chosen (or missing) default sensor units
+ Missing/incomplete metadata for instruments including instrument descriptions, serial numbers, calibration dates, etc.

[<b>Well, those days are over...</b>]()