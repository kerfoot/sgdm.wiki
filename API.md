> [Wiki](https://github.com/kerfoot/sgdm/wiki) ▸ **Dba Class API**

# Contents
+ [Background](#background)
+ [Class Dba](#class-dba)
+ [Properties](#properties)
    + [data](#data)
    + [dba_files](#dba_files)
    + [dba_info](#dba_info)
    + [profiles](#profiles)
    + [segment_profiles](#segment-profiles)
+ [Processing Methods](#processing-methods)
    + [process_gps](#process_gps)
    + [process_raw_ctd](#process_raw_ctd)
    + [index_profiles](#index_profiles)
+ [Selection Methods](#selection-methods)
    + [get_tz_variables](#get_tz_variablesvariable_names)
+ [Plotting Methods](#plotting-methods)
    + [plot_yo](#plot_yo)
    + [plot_profiles](#plot_profiles)
    + [scatter_timeseries](#scatter_timeseries)
+ [XArray](#xarray)

# Background


# Class Dba
The [Dba Class]() is instantiated with a list of one or more dba files:

    > from sgdm import Dba
    
    > dba = Dba([dba1,...], **kwargs)

All files are loaded and aggregated into a pandas [DataFrame](), sorted by time and indexed by <b>m_present_time</b>:

    > dba.data.index.name
    'time'  

Along with a time index, an important consideration with the Slocum glider is selection of a depth/pressure sensor.  All depth/pressure related processing is performed using a selected depth/pressure sensor.  Once the dba files are loaded, the [Dba]() class chooses a depth/pressure sensor from those available in the dba files. Default selection of the depth/pressure is determined as follows:

1. If Dba([dba_files], ctd=False), then the basic CTD variable processing is not performed and <b>sci_water_pressure</b> is selected, provided it is available.  If it is not found in the dba files, then the first sensor available in [dba.depth_vars]() is chosen.
2. If Dba([dba_files], ctd=True), then <b>depth_raw</b> is selected.

Available depth/pressure sensors are available via the [dba.depth_vars]() property:

    > pp(dba.depth_vars)
    ['m_depth',
    'm_pressure',
    'm_water_depth',
    'sci_water_pressure',
    'pressure_raw',
    'depth_raw']

The selected depth/pressure sensor is available via the [dba.depth_sensor]() property:

    > dba.depth_sensor
    'depth_raw'

You may also specify basic processing (<b>not performed by default</b>) through the following optional <b>kwargs</b>:

+ <b>gps=True</b>: convert all native gps sensors from NMEA coordinates to decimal degrees, remove bad GPS hits, interpolate m_gps_lat and m_gps_lon and add the interpolated sensors as new columns (latitude and longitude, respectively).
+ <b>ctd=True</b>: rename core CTD variables and calculate core CTD products.  Renamed variables end in <b>'_raw'</b>.
+ <b>profiles=True</b>: index the start and stop times for all profiles contained in the depth time-series.

With none of the <b>kwargs</b> specified, the default instantiation syntax is:

    > from sgdm import Dba
    
    > dba = Dba([dba1,...], gps=False, ctd=False, profiles=False)

## Processing Methods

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

Indexes the depth time-series to find the start and stop times of all profiles contained in the instance.  The depth time-series uses <b>dba.depth_sensor</b> for the depth/pressure values.  This results in the following additions to the instance:

+ [dba.profiles](#profiles)
+ dba.data['profile_id']: 0 based integer specifying the profile.
+ dba.data['profile_time']: mean time of the indexed profile.

## Selection Methods

Shortcut methods for selecting portions of the [self.df](#df) DataFrame.

### _get_tz_variables(variable_names)_

Returns a data frame containing the time-series of depth and the specified variable names in which all rows containing at least one NaN are removed. The depth column is taken from self.depth_sensor.

    > dba.get_tz_variable(['temperature_raw', 'profile_id'])
                                   depth_raw  temperature_raw  profile_id
    time
    2017-04-24 13:08:04.021059990   0.238154           9.8455         1.0
    2017-04-24 13:08:09.818759918   0.238154           9.8455         1.0
    2017-04-24 13:09:22.273960114   0.317539           9.8333         1.0
    2017-04-24 13:09:24.290040016   0.377077           9.8298         1.0
    2017-04-24 13:09:26.297909975   0.456462           9.8313         1.0
                                      ...              ...         ...
    2017-04-24 23:52:46.301209927   0.138924          10.1768       240.0
    2017-04-24 23:52:48.329010010   0.198463          10.1759       240.0
    2017-04-24 23:52:50.349760056   0.158770          10.1765       240.0
    2017-04-24 23:52:52.363130093   0.129001          10.1758       240.0
    2017-04-24 23:52:54.367739916   0.109155          10.1768       240.0
    [15388 rows x 3 columns]

## Properties

### _data_

Pandas [DataFrame](https://pandas.pydata.org/docs/reference/frame.html) containing all of the parsed and derived variables from the dba file(s), indexed and sorted by time, i.e.:

    > dba.data.info()

    <class 'pandas.core.frame.DataFrame'>
    DatetimeIndex: 37611 entries, 2017-04-24 13:08:04.021059990 to 2017-04-24 23:54:53.770940065
    Data columns (total 89 columns):
    c_fin                              6885 non-null float64
    c_heading                          6421 non-null float64
    c_pitch                            6418 non-null float64
    c_roll                             22 non-null float64
    c_wpt_lat                          27 non-null float64
    c_wpt_lon                          27 non-null float64
    m_altitude                         480 non-null float64
    m_appear_to_be_at_surface          6917 non-null float64
    m_coulomb_amphr                    6917 non-null float64
    m_depth                            6894 non-null float64
    m_fin                              6917 non-null float64
    ...
    conductivity_raw                   16512 non-null float64
    pressure_raw                       16512 non-null float64
    temperature_raw                    16512 non-null float64
    segment                            37611 non-null object
    the8x3_filename                    37611 non-null object
    depth_raw                          16512 non-null float64
    latitude                           37611 non-null float64
    longitude                          37611 non-null float64
    profile_time                       36052 non-null object
    profile_ind                        0 non-null float64
    profile_dir                        36052 non-null object
    practical_salinity_raw             16512 non-null float64
    density_raw                        16512 non-null float64
    sound_speed_raw                    16512 non-null float64
    profile_id                         36052 non-null float64
    dtypes: float64(79), object(10)
    memory usage: 27.1+ MB

### _dba_files_

Pandas [DataFrame](https://pandas.pydata.org/docs/reference/frame.html) containing the headers from each dba file(s), indexed and sorted by creation time, i.e.:

    > dba.dba_files
    <class 'pandas.core.frame.DataFrame'>
    DatetimeIndex: 18 entries, 2017-04-24 13:08:26+00:00 to 2017-04-24 22:48:45+00:00
    Data columns (total 17 columns):
    file                  18 non-null object
    dbd_label             18 non-null object
    encoding_ver          18 non-null object
    num_ascii_tags        18 non-null object
    all_sensors           18 non-null object
    filename              18 non-null object
    the8x3_filename       18 non-null object
    filename_extension    18 non-null object
    filename_label        18 non-null object
    mission_name          18 non-null object
    fileopen_time         18 non-null object
    sensors_per_cycle     18 non-null object
    num_label_lines       18 non-null object
    num_segments          18 non-null object
    segment_filename_0    18 non-null object
    path                  18 non-null object
    bytes                 18 non-null int64
    dtypes: int64(1), object(16)
    memory usage: 2.5+ KB

## _dba_info_

Pandas [DataFrame](https://pandas.pydata.org/docs/reference/frame.html) containing the filename and size of each dba file, indexed and sorted by creation time, i.e.:

    > dba.dba_info
                                                 filename_label    bytes
    created_time
    2017-04-24 13:08:26+00:00   ru28-2017-113-0-0-dbd(02190000)    35406
    2017-04-24 13:12:51+00:00   ru28-2017-113-1-0-dbd(02200000)   366344
    2017-04-24 13:50:29+00:00   ru28-2017-113-2-0-dbd(02210000)   391548
    2017-04-24 14:20:48+00:00   ru28-2017-113-3-0-dbd(02220000)  2443826
    2017-04-24 15:32:17+00:00   ru28-2017-113-3-1-dbd(02220001)    30168
    2017-04-24 15:33:50+00:00   ru28-2017-113-3-2-dbd(02220002)  2490547
    2017-04-24 16:45:21+00:00   ru28-2017-113-3-3-dbd(02220003)    29661
    2017-04-24 16:46:53+00:00   ru28-2017-113-3-4-dbd(02220004)  2486391
    2017-04-24 17:57:34+00:00   ru28-2017-113-3-5-dbd(02220005)    30183
    2017-04-24 17:59:07+00:00   ru28-2017-113-3-6-dbd(02220006)  2467794
    2017-04-24 19:09:13+00:00   ru28-2017-113-3-7-dbd(02220007)    30179
    2017-04-24 19:10:47+00:00   ru28-2017-113-3-8-dbd(02220008)  2454422
    2017-04-24 20:21:28+00:00   ru28-2017-113-3-9-dbd(02220009)    30751
    2017-04-24 20:23:06+00:00  ru28-2017-113-3-10-dbd(02220010)  2517240
    2017-04-24 21:33:45+00:00  ru28-2017-113-3-11-dbd(02220011)    30730
    2017-04-24 21:35:21+00:00  ru28-2017-113-3-12-dbd(02220012)  2511371
    2017-04-24 22:47:11+00:00  ru28-2017-113-3-13-dbd(02220013)    30187
    2017-04-24 22:48:45+00:00  ru28-2017-113-3-14-dbd(02220014)  2532682

## _profiles_

Pandas [DataFrame](https://pandas.pydata.org/docs/reference/frame.html) containing information on each indexed profile:

    > dba.profiles.info()
    <class 'pandas.core.frame.DataFrame'>
    DatetimeIndex: 240 entries, 2017-04-24 13:09:08.833880067 to 2017-04-24 23:51:14.220704913
    Data columns (total 7 columns):
    total_seconds    240 non-null float64
    num_points       240 non-null int64
    direction        240 non-null object
    start_time       240 non-null datetime64[ns]
    end_time         240 non-null datetime64[ns]
    start_depth      240 non-null float64
    end_depth        240 non-null float64
    dtypes: datetime64[ns](2), float64(3), int64(1), object(1)
    memory usage: 15.0+ KB

## _Segment Profiles_

This property is a Pandas data frame containing the number of indexed profiles for each dba segment, sorted by file creation time:

    > dba.segment_profiles
    Out[4]:
                                          segment  num_profiles
    created_time
    2017-04-24 13:08:26+00:00   ru28-2017-113-0-0             2
    2017-04-24 13:12:51+00:00   ru28-2017-113-1-0             6
    2017-04-24 13:50:29+00:00   ru28-2017-113-2-0             6
    2017-04-24 14:20:48+00:00   ru28-2017-113-3-0            36
    2017-04-24 15:33:50+00:00   ru28-2017-113-3-2            30
    2017-04-24 16:46:53+00:00   ru28-2017-113-3-4            28
    2017-04-24 17:59:07+00:00   ru28-2017-113-3-6            28
    2017-04-24 19:10:47+00:00   ru28-2017-113-3-8            26
    2017-04-24 20:23:06+00:00  ru28-2017-113-3-10            26
    2017-04-24 21:35:21+00:00  ru28-2017-113-3-12            26
    2017-04-24 22:48:45+00:00  ru28-2017-113-3-14            26

## Plotting Methods

### _plot_yo_

Plot the depth time-series and, optionally, the indexed yos. Returns the axes object in the event that you would like to make changes to the plot prior to rendering.

    > ax = dba.plot_yo(profiles=True)
    > plt.show()

### _plot_profiles_

Plot sensor_name profiles, i.e.: 'temperature_raw'.  Returns the axes object in the event that you would like to make changes to the plot prior to rendering.

    > ax = dba.plot_profiles('temperature_raw')
    > plt.show()

### _scatter_timeseries_

Plot a colorized time series plot of the specified sensor using a rainbow colormap.  Minimum and maximum colormap values are taken from the dataset.

    > ax = dba.scatter_timeseries('temperature_raw')
    > plt.show()

An alternate colormap can be specified (i.e.: from the cmocean package) as follows:
 
    > import cmocean.cm as cmo
    > ax = dba.scatter_timeseries('temperature_raw', colormap=cmo.thermal)
    > plt.show()

You can specify colormap minimum/maximum values using:

    > import cmocean.cm as cmo
    > ax = dba.scatter_timeseries('temperature_raw', colormap=cmo.thermal, cmin=5., cmax=10.)
    > plt.show()

# XArray

### _to_xarray()_

Export the Dba dataframe (dba.data) to an [xarray Dataset](http://xarray.pydata.org/en/stable/data-structures.html#dataset) by performing the following steps:

1. Convert the dataframe to a dataset object.
2. The attributes contained in <b>dba.column_defs</b> are attached to each of the respective [DataArray](http://xarray.pydata.org/en/stable/data-structures.html#dataarray) in the Dataset.
3. Default encodings are set on each [DataArray](http://xarray.pydata.org/en/stable/data-structures.html#dataarray) in the Dataset to provide for efficient writing of NetCDF files.

For example:

    > ds = dba.to_xarray()
    > ds.to_netcdf('/tmp/out.nc')

