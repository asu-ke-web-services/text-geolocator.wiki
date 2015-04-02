# geolocator.py

This page covers the file _geolocator.py_ and the classes and operations within it. It is responsible for finding latitude/longitude coordinates of all given locations through use of the **geonames** database, as well as applying weights to the list of locations to improve the accuracy of the returned result. 

For more information on the specifics of how weighting is done in this application, please visit the Weights wiki page.

## Overview

Much of the nitty gritty details on how this file performs its task can be found in the developer's guide. The following is a brief, high-level overview:

1. The server gives a Geolocator instance a list of tagged Locations
2. The Geolocator submits each location to the Geocoder
3. The Geocoder queries the **geonames** database and returns all locations matching the name of the location then returns the matches (where each is a LocationWrap* object and all are stored in a LocationHits** object) to the Geolocator
4. The Geolocator stores these matches in a LocationHitsContainer***
5. If weights are ON, then the container is given to the Weightifier
6. All locations in the container are then given to the GeoJSONer which builds a geojson object.
7. The geojson object is then returned to the server.

### Footnotes

\* A LocationWrap is a wrapper around the Location object from models.py. It is used to extend a Location's functionality by giving it attributes for weights and admin names.

\*\* A LocationHits object is container for a list of LocationWrap objects.

\*\*\* A LocationHitsContainer object is a container for a list of LocationHits objects.