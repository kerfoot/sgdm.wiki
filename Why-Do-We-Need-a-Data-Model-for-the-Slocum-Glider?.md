> [Wiki](https://github.com/kerfoot/sgdm) ▸ **The Need for a Slocum Glider Data Model**

A long time ago in a galaxy far far away, the primary development goal for the [Webb Research Corporation Slocum](http://www.teledynemarine.com/slocum-glider) glider team was to make sure that clients were able to throw a glider in the ocean, let it swim around for a while, collect data, and recover it. The focus was on ensuring prospective clients that the $150K investment was worthwhile, but came at the expense of designing a data model that would allow oceanographers to collect, manage, process and distribute the collected data sets to the atmospheric and ocean modeling community...

Over the last 20+ years, a large number of public, private and government oceanographic institutions have committed tens (hundreds?) of millions of dollars to prove prove the viability of the Slocum glider platform. A large suite of sensors have been integrated into the glider payloads by numerous instrumentation companies, resulting in a highly cost-effective and configurable ocean exploration platform. Slocum gliders are now the most widely used ocean glider variant providing real-time and delayed-mode physical, biological and chemical observations in the world's oceans.

While money has continued to flow to both [TWRC]() and the associated instrumentation companies as a result of these efforts, scientists and data providers have seen very little return on this investment, in terms of data quality, management and accessibility. As a result of this, the honus has been squarley placed on the shoulders of the glider operators to develop customized tools for the parsing, processing, quality control, data storage and data distribution. Notable examples include:

+ [SOCIB glider_toolbox](https://github.com/socib/glider_toolbox)
+ [EGO Glider Processing](https://www.seanoe.org/data/00343/45402/)
+ [SOCCO GliderTools](https://gitlab.com/socco/GliderTools)
+ [ANFOG Gliderscope](http://imos.org.au/gliderscope/)

While this has resulted in a number of publicly available software packages addressing some of these issues, the larger issue of a standards-based Slocum glider data model remains elusive...

[<b>Those days are over...</b>]()