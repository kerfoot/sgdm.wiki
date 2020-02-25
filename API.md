> [Wiki](https://github.com/kerfoot/sgdm/wiki) ▸ **Dba Class API**

# Class Dba
The [Dba Class]() is instantiated with a list of one or more dba files:

    > from sgdm import Dba
    
    > dba = Dba([dba1,...], **kwargs)

All files are loaded and aggregated into a pandas [DataFrame](), sorted by time and indexed by <b>m_present_time</b>.  You may also specify basic processing (<b>not performed by default</b>) through the following optional <b>kwargs</b>:

+ <b>gps=True</b>: convert all native gps sensors from NMEA coordinates to decimal degrees, remove bad GPS hits, interpolate m_gps_lat and m_gps_lon and add the interpolated sensors as new columns (latitude and longitude, respectively).
+ <b>ctd=True</b>: rename core CTD variables and calculate core CTD products.  Renamed variables end in <b>'_raw'</b>.
+ <b>profiles=True</b>: index the start and stop times for all profiles contained in the depth time-series.

# Methods

# Properties