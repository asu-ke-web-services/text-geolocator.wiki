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

## Examples
 
### Example 1

Text: "I am from Phoenix, Arizona"
Response from Geonames: 20+ Phoenix hits, 10+ Arizona hits

For the purpose of this example, we will limit the returned hits to the United States and the following:

    * Phoenix
          1. Phoenix, Maricopa, AZ
          2. Phoenix, Putnam, GA
          3. Phoenix, Cook, IL
          4. Phoenix, Bexar, TX
    * Arizona
          5. Arizona, Claiborne, LA
          6. Arizona, Walker, TX

Processing the locations looks like this:

    1. Phoenix, Maricopa, AZ
           a. Phoenix matches: weight += 1 for 2.Phoenix, 3.Phoenix, 4.Phoenix
           b. Maricopa matches: None
           c. AZ (Arizona) matches: weight += 1 for 5.Arizona, 7.Arizona
           d. TOTAL WEIGHT = 5
    2. Phoenix, Putnam, GA
           a. Phoenix matches: (same for 1.a)
           b. Putnam matches: None
           c. GA (Georgia) matches: None
           d. TOTAL WEIGHT = 3 
    3. Phoenix, Cook, IL
           a. Phoenix matches: (same for 1.a)
           b. Cook matches: None
           c. IL (Illinois) matches: None
           d. TOTAL WEIGHT = 3 
    4. Phoenix, Bexar, TX
           a. Phoenix matches: (same for 1.a)
           b. Bexar matches: None
           c. TX (Texas) matches: weight += 1 for 6.Texas
           d. TOTAL WEIGHT = 4
    5. Arizona, Claiborne, LA, CA
           a. Arizona matches: weight += 1 for 1.Arizona, 6.Arizona
           b. Claiborne matches: None
           c. LA (Los Angeles) matches: None
           d. CA (California) matches: None
           e. TOTAL WEIGHT = 2
    6. Arizona, Walker, TX
           a. Arizona matches: weight += 1 for 1.Arizona, 5.Arizona
           b. Claiborne matches: None
           c. TX (Texas) matches: weight += 1 for 4.Texas
           d. TOTAL WEIGHT = 3 

Final Results:

    * Max weight for "Phoenix": 1. Phoenix, Maricopa, AZ
    * Max weight for "Arizona": 2. Arizona, Walker, TX

## Future Improvements

The weighting algorithm is in need of performance improvements as it takes a long time to run through every tagged location, especially in larger documents.

    * Maybe try to cut out outliers by customizing the geonames queries?

