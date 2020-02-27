
# Recipes
+ [Creating a Dba Object](#creating-a-dba-object)

## _Creating a Dba Object_

<b>Problem: You want to create and instance of the Dba class for a list of raw dba files</b>

Here's how to create an instance of the [Dba Class]() that loads a list of raw dba files from a specific time range of a deployment:

    > import logging
    > import datetime
    > from sgdm.osdba import ls_dbas
    > from sgdm import Dba

    # Set up logging
    > log_level = getattr(logging, 'INFO')
    > log_format = '%(asctime)s:%(module)s:%(levelname)s:%(message)s [line %(lineno)d]'
    > logging.basicConfig(format=log_format, level=log_level)

    # Look for raw dba files from 2017-04-24 to 2017-04-25
    > dt0 = datetime.datetime(2017, 4, 24, 0, 0, 0)
    > dt1 = datetime.datetime(2017, 4, 25, 0, 0, 0)

    # Location of the raw dba files
    > dba_dir = '/Users/kerfoot/datasets/gliders/rucool/deployments/2017/ru28-20170424T1310/data/in/ascii/dbd'
    > dbas = ls_dbas(dba_dir, dt0=dt0, dt1=dt1)

    # Set gps,ctd and profile processing parameters
    > process_gps = False
    > process_ctd = False
    > index_profiles = True

    # Create the Dba instance
    > dba = Dba(dbas, gps=process_gps, ctd=process_ctd, profiles=index_profiles)

This creates an instance of the [Dba Class]() containing the files from 2017-04-24:

    > dba
    <Dba(num_dbas=18, profiles=240, gps=False, ctd=False, keep_gld_dups=False)>

And the time-sorted data frame:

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
    sci_lisst_rbn2_index               16706 non-null float64
    sci_lisst_timestamp                16706 non-null object
    sci_lisst_totvol                   16706 non-null float64
    sci_m_present_secs_into_mission    30696 non-null float64
    sci_m_present_time                 30696 non-null object
    sci_m_science_on                   29 non-null float64
    sci_oxy3835_wphase_bamp            8325 non-null float64
    sci_oxy3835_wphase_bphase          8325 non-null float64
    sci_oxy3835_wphase_bpot            8325 non-null float64
    sci_oxy3835_wphase_dphase          8325 non-null float64
    sci_oxy3835_wphase_is_installed    29 non-null float64
    sci_oxy3835_wphase_oxygen          8325 non-null float64
    sci_oxy3835_wphase_ramp            8325 non-null float64
    sci_oxy3835_wphase_rawtemp         8325 non-null float64
    sci_oxy3835_wphase_rphase          8325 non-null float64
    sci_oxy3835_wphase_saturation      8325 non-null float64
    sci_oxy3835_wphase_temp            8325 non-null float64
    sci_oxy3835_wphase_timestamp       8325 non-null object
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
