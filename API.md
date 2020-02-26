> [Wiki](https://github.com/kerfoot/sgdm/wiki) ▸ **Dba Class API**

# Contents
+ [Class Dba](#class-dba)
+ [Properties](#properties)
+ [Methods](#methods)
    + [process_gps](#process_gps)
    + [process_raw_ctd](#process_raw_ctd)
    + [index_profiles](#index_profiles)

## Class Dba
The [Dba Class]() is instantiated with a list of one or more dba files:

    > from sgdm import Dba
    
    > dba = Dba([dba1,...], **kwargs)

All files are loaded and aggregated into a pandas [DataFrame](), sorted by time and indexed by <b>m_present_time</b>.  You may also specify basic processing (<b>not performed by default</b>) through the following optional <b>kwargs</b>:

+ <b>gps=True</b>: convert all native gps sensors from NMEA coordinates to decimal degrees, remove bad GPS hits, interpolate m_gps_lat and m_gps_lon and add the interpolated sensors as new columns (latitude and longitude, respectively).
+ <b>ctd=True</b>: rename core CTD variables and calculate core CTD products.  Renamed variables end in <b>'_raw'</b>.
+ <b>profiles=True</b>: index the start and stop times for all profiles contained in the depth time-series.

With none of the <b>kwargs</b> specified, the default instantiation syntax is:

    > from sgdm import Dba
    
    > dba = Dba([dba1,...], gps=False, ctd=False, profiles=False)

## Methods

### _process_gps()_

Performs the following:
1. Replaces the default value (69696969) for all GPS variables with NaN.
2. Converts all GPS variables (units=lat or units=lon) from degrees minutes decimal minutes to decimal degrees.
3. Provided <b>m_gps_lat</b> and <b>m_gps_lon</b> (actual GPS fixes) are contained in the dba(s), linearly interpolates these values and renames them to <b>latitude</b> and <b>longitude</b>, respectively.
4. Updates the corresponding column definitions for all processed sensors with CF-compliant attributes and associated metadata.

### _process_raw_ctd(p='sci_water_pressure', t='sci_water_temp', c='sci_water_cond')_

Performs the following:
1. Rename the following variables:
    + data_frame.index.name -> <b>'time'</b>
    + t -> <b>'temperature_raw'</b>
    + p -> <b>'pressure_raw'</b>
    + c -> <b>'conductivity_raw'</b>
2. Convert pressure_raw from units of bar to decibar
3. If <b>latitude</b> and <b>longitude</b> variables exist (from <b>process_gps()</b> above), calculate depth and add as a new variable <b>depth_raw</b>.
4. Calculate the following products and add as new variables:
    + <b>salinity_raw</b>
    + <b>density_raw</b>
    + <b>sound_speed_raw</b>
5. Updates the corresponding column definitions for all processed sensors with CF-compliant attributes and associated metadata.

### _index_profiles()_

## Properties