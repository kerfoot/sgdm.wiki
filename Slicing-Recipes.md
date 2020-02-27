> [Wiki](https://github.com/kerfoot/sgdm/wiki) ▸ [Cookbook](https://github.com/kerfoot/sgdm/wiki/Cookbook) ▸ **Slicing Recipes**

# Recipes
+ [Extract Segment Data Frame](#extract-segment-data-frame)

## Extract Segment Data Frame

<b>Problem: You want to pull all of the data from a single dba segment and return it as a data frame</b>

An instance of the [Dba Class]() can be created by specifying a list of one or more Slocum dba files.  Once the instance has been created, the [dba.segment_profiles](https://github.com/kerfoot/sgdm/wiki/API#segment-profiles) can be inspected to see the number of indexed profiles per segment.

A typical exercise involves loading one or more dba files, finding a specific segment either by file creation time and/or number of profiles, and then working with that segment.  It is often simpler and more memory efficient to work with a data frame of a single segment rather than multiple segments.  Here's an example of creating a data frame this way.

First, let's create an instance of the [Dba Class]() with a list of raw dba files:

