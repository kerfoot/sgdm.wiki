So, how'd we get here? Read on if you want to know more...

# Contents
+ [Background](#background)
+ [This Sucks!](#slocum-glider-data-status-quo)
+ [Let's Fix What Sucks](#a-new-data-model)
+ [Slocum Glider Data File Primer](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer)

## Background

Henry Stommel spoke of:

> "A really new method...one that would
provide subsurface data on a scale and at a frequency
that matched what remote sensing by satelIite provided for the sea surface. Multiplying the number of
ships by a factor of 100 was economically out of the
question."

Built around Doug Webb's underwater glider concept, Stommel's imagination was sparked by the opportunity gliders provided to broaden our understanding of the oceans and perhaps even more important to him, by the potential it had to draw peoples interest and excitement for ocean dynamics.

The initial goals were to build a platform that achieved the following:
+ Deployable by a single operator via small boat
+ Configurable to a wide variety of scientific objectives
+ <b>Used minimal energy to extend endurance</b>

Unquestionably, all of these objectives have been addressed by the design and evolution of the Slocum platform. Unfortunately, these goals were achieved at a significant data processing, quality control and storage cost. Despite repeated attempts to address the outstanding data management issues, [TWRC]() has refused to address them. It is now up to the growing Slocum glider user group to take action. At least one of the other major glider builders have determined that data quality and management are important. It's unfortunate that TWRC does not feel the same way.

## Slocum Glider Data Status Quo

So, if you don't want to venture any further down the rabbit hole, here's what you'll need to deal with...

The original design of the Slocum data file format can be found [here](https://marine.rutgers.edu/~kerfoot/slocum/data/readme/wrc_doco/dbd_file_format.txt)

But here are the cliff notes, from a data manager's point of view:

+ The sensor names are nondescript
+ Units are subject to the motivation of the TWRC staff member on the day they decide to integrate the sensor.  This results in units that aren't in the same [CF-compliance](http://cfconventions.org/) ballpark or, for that matter, make any sense to the end-user.


## A New Data Model