# SGDM: Slocum Glider Data Model

The Slocum Glider Data Model implements a single class, the [Dba](https://github.com/kerfoot/sgdm/wiki/API), to achieve the following goals:

+ [Consistent interface to one or more dba files](#parsing-and-aggregating-dba-files)
+ [Basic quality control]() of raw glider sensors
+ [Meaningful metadata]():
    + [Conform to established practices & conventions]()
    + [Addition of descriptive attributes]()
+ [Conversion/interpolation of GPS variables]()
+ [Renaming of core variables]()
+ [Derivation of core physical parameters]()
+ [Efficient & language agnostic data storage]()
+ [Time-series & profile-based data access]()
+ [Integration with existing and yet-to-be-developed processing toolboxes]()
+ [Simplified visualizations for data investigation & analysis]()

## Parsing and Aggregating Dba Files

The [Dba]() class is instantiated with a list of one or more [dba files](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer).  Each file is loaded into a [pandas DataFrame](https://pandas.pydata.org/docs/reference/frame.html) and then all data frames are concatenated into a single DataFrame, sorted by time and the index is set to m_present_time.

When renamed, converted and merged from the 8.3 format (i.e.: <b>00010000.dbd</b>) to the dba format (i.e.: <b>ru28_2017_113_0_0_dbd.dat</b>), the resulting filenames are listed in [asciibetical](https://en.wikipedia.org/wiki/ASCII#Character_order), not temporal order.  We have included a utility function, [list_dbds](), that can be used to search for the list of dba files (optionally filtered by a time range) sorted in temporal order.
