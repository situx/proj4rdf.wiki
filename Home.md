Welcome to the proj4rdf wiki!

# CRS or SRS?
Coordinate Reference System (CRS) and Spatial Reference System (SRS) are often taken to be synonyms. For CRS it is clear that referencing can only take place by coordinates (arrays of numbers). SRS could encompass other frameworks for spatial referencing, like [geocode systems](https://en.wikipedia.org/wiki/Geocode). 

# Related initiatives

* [PROJ](https://proj.org/about.html) - a library for coordinate transformations
PROJ does not handle vertical coordinates
* OGC CRS WKT




# Possible requirements and use cases for an SRS ontology
* Support definition of dynamic SRSs
* Allow easy definition of custom SRSs
* Allow easy transformation between SRSs
* Allow SRSs that are not based on coordinates (for example: [what3words](https://what3words.com/) or [Geohash](https://en.wikipedia.org/wiki/Geohash))
