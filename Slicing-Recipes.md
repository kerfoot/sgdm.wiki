> [Wiki](https://github.com/kerfoot/sgdm/wiki) ▸ [Cookbook](https://github.com/kerfoot/sgdm/wiki/Cookbook) ▸ **Slicing Recipes**

# Recipes
+ [Extract Segment Data Frame](#extract-segment-data-frame)

## Extract Segment Data Frame

<b>Problem: You want to pull all of the data from a single dba segment and return it as a data frame</b>

An instance of the [Dba Class]() can be created by specifying a list of one or more Slocum dba files.  Once the instance has been created, the [dba.segment_profiles](https://github.com/kerfoot/sgdm/wiki/API#segment-profiles) can be inspected to see the number of indexed profiles per segment.

A typical exercise involves loading one or more dba files, finding a specific segment either by file creation time and/or number of profiles, and then working with that segment.  It is often simpler and more memory efficient to work with a data frame of a single segment rather than multiple segments.  Here's an example of creating a data frame this way.

After you've [created and instance of the Dba Class](https://github.com/kerfoot/sgdm/wiki/Dba-Recipes#creating-a-dba-object), let's grab the segment that contains the most profiles:
    > dba.segment_profiles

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

Segment 'ru28-2017-113-3-0' is the one we're looking for.  We can use pandas [loc method]() to slice out this portion of the dataset and return a data frame:

    > segment_df = dba.data.loc[dba.df['segment'] == 'ru28-2017-113-3-0']
    
    > segment_df.info()
    <class 'pandas.core.frame.DataFrame'>
    DatetimeIndex: 4400 entries, 2017-04-24 14:20:26.065000057 to 2017-04-24 15:27:49.926090002
    Data columns (total 89 columns):
    c_fin                              807 non-null float64
    c_heading                          751 non-null float64
    c_pitch                            750 non-null float64
    c_roll                             2 non-null float64
    c_wpt_lat                          4 non-null float64
    c_wpt_lon                          4 non-null float64
    m_altitude                         45 non-null float64
    m_appear_to_be_at_surface          814 non-null float64
    m_coulomb_amphr                    814 non-null float64
    m_depth                            806 non-null float64
    m_fin                              814 non-null float64
    m_final_water_vx                   2 non-null float64
    m_final_water_vy                   2 non-null float64
    m_gps_full_status                  35 non-null float64
    m_gps_lat                          17 non-null float64
    m_gps_lon                          17 non-null float64
    ...
    conductivity_raw                   1924 non-null float64
    pressure_raw                       1924 non-null float64
    temperature_raw                    1924 non-null float64
    segment                            4400 non-null object
    the8x3_filename                    4400 non-null object
    depth_raw                          1924 non-null float64
    latitude                           4400 non-null float64
    longitude                          4400 non-null float64
    profile_time                       4239 non-null object
    profile_ind                        0 non-null float64
    profile_dir                        4239 non-null object
    practical_salinity_raw             1924 non-null float64
    density_raw                        1924 non-null float64
    sound_speed_raw                    1924 non-null float64
    profile_id                         4239 non-null float64
    dtypes: float64(79), object(10)
    memory usage: 3.0+ MB

that contains only the data from the specified segment:

    > segment_df.segment.unique()
    array(['ru28-2017-113-3-0'], dtype=object)