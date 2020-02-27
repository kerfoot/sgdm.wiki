> [Wiki](https://github.com/kerfoot/sgdm/wiki) ▸ [Cookbook](https://github.com/kerfoot/sgdm/wiki/Cookbook) ▸ **Profiles Recipes**

# Recipes
+ [Plot Profiles per Segment](#profiles-per-segment-time-series)

## Profiles per Segment Time Series

<b>Problem: We'd like to plot the time-series of the number of profiles per Slocum dba file.</b>

To do this, we need a DataFrame that displays the number of indexed profiles per glider segment.  We can get this using:

    > segment_profiles = dba.profiles.groupby('segment', sort=False).size().reset_index(name='num_profiles')
    
                   segment  num_profiles
    0    ru28-2017-113-0-0             2
    1    ru28-2017-113-1-0             6
    2    ru28-2017-113-2-0             6
    3    ru28-2017-113-3-0            36
    4   ru28-2017-113-3-10            26
    5   ru28-2017-113-3-12            26
    6   ru28-2017-113-3-14            26
    7    ru28-2017-113-3-2            30
    8    ru28-2017-113-3-4            28
    9    ru28-2017-113-3-6            28
    10   ru28-2017-113-3-8            26

We'd like to plot the the number of profiles per segment as a time-series but, although this data frame is sorted by increasing segment name, there are no datetime values.  We do, however, have the file open time (created_time) as the index of the dba.dba_files data frame:

    dba.dba_files.info()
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

So, what we need to do is to merge these 2 data frames on the segment file name contained in segment_profiles and dba.dba_files.  These columns are 'segment' and 'segment_filename_0', respectively.

Merging 2 pandas data frames on a common column is similar to an [SQL LEFT JOIN](https://www.w3schools.com/sql/sql_join_left.asp) and is accomplished with the following line:

    > profile_ts = pd.merge(left=segment_profiles, right=dba.dba_files.reset_index(), left_on='segment', right_on='segment_filename_0')[['created_time', 'segment', 'num_profiles']].set_index('created_time')

We need to reset the index on dba.dba_files as it is the 'created_time' datetime that we'd like to use for our time series.  This results in a merged data frame:

    profile_ts.info()
    <class 'pandas.core.frame.DataFrame'>
    DatetimeIndex: 11 entries, 2017-04-24 13:08:26+00:00 to 2017-04-24 22:48:45+00:00
    Data columns (total 2 columns):
    segment         11 non-null object
    num_profiles    11 non-null int64
    dtypes: int64(1), object(1)
    memory usage: 264.0+ bytes

We can then plot the time-series with:

    > profile_ts.plot(y='num_profiles', linestyle='None', marker='o', markerfacecolor='None', markeredgecolor='k')
    > plt.show()

The profiles_ts data frame is stored in the [Dba.segment_profiles]() property.
