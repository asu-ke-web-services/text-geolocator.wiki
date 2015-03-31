# Weights

## Background

The [Geonames database](http://www.geonames.org/export/) contains a vast list of locations from all around the world. Each "location" has the following four fields (descriptions taken from [geonames data readme.txt](http://download.geonames.org/export/dump/readme.txt)):

    1. admin1 code  - fipscode
    2. admin2 code  - code for the second administrative division, a county in the US
    3. admin3 code  - code for third level administrative division
    4. admin4 code  - code for fourth level administrative division
    5. country code - ISO-3166 2-letter country code, 2 characters

These four data points are used to apply a weight value to each location to improve the accuracy of the application.

## Approach

First, the NER Tagger tags words in the text as locations. Then, all entries for each tagged location are retrieved from the database. At this point, the admin codes are viewable but just as codes, so their full names must be retrieved from the database. 

After each location has been paired with the full names of its admin codes, the weighting process can begin. The psuedocode of that process looks like this:

    1. Iterate over all locations retrieved from database
           b. names_list = (location name, location admin1 name, location admin2 name,
                            location admin3name, location admin4name, location country name)
           a. Iterate over names_list
                  i. Iterate over all locations
                          1. if names_list[i] matches any of the location's names,
                             then weight++ for that location
    2. Find max weight for each tagged location
    3. Return highest weighted locations

## Implementation

See the developer's guide for weighter.py.

## Future Improvements

The weighting algorithm is in need of performance improvements as it takes a long time to run through every tagged location, especially in larger documents.

    * Maybe try to cut out outliers by customizing the geonames queries?

