This is the proj4rdf wiki - a collection of background information for the project.

# CRS or SRS?
Coordinate Reference System (CRS) and Spatial Reference System (SRS) are often taken to be synonyms. For CRS it is clear that referencing can only take place by coordinates (arrays of numbers). SRS could encompass other frameworks for spatial referencing, like [geocode systems](https://en.wikipedia.org/wiki/Geocode). 

# Related initiatives
* [PROJ](https://proj.org/about.html) - a library for coordinate transformations.

    Notes: 
    1. PROJ does not handle vertical coordinates
    2. From the [FAQ](https://proj.org/faq.html): WKT or SRID’s are preferred over PROJ strings as they can contain more information about a given CRS
* OGC [CRS Well Known Text (WKT)](http://docs.opengeospatial.org/is/18-010r7/18-010r7.html)
* OGC Discrete Global Grid Systems (DGGS)
* OGC Abstract Specification Topic 2: [Referencing by coordinates](https://docs.opengeospatial.org/as/18-005r4/18-005r4.html) (equal to ISO 19111:2018)
* The OGC maintains a registry of CRS URIs at http://www.opengis.net/def/crs
* [EPSG Geodetic Parameter Dataset](https://epsg.org/home.html) (based on ISO 19111)
* https://spatialreference.org/
* Ontology for CRS by IGN France: http://data.ign.fr/def/ignf/20190213.htm (based on ISO 19111)
* [IfcOwl](https://pi.pauwel.be/evoc/ifc_W3ID/20151211/IFC4_ADD1/) contains CRS elements. For example: [IfcCoordinateReferenceSystem](https://pi.pauwel.be/evoc/ifc_W3ID/20151211/IFC4_ADD1/#IfcCoordinateReferenceSystem).

# Possible requirements and use cases for an SRS ontology
* Support definition of dynamic SRSs
* Allow easy definition of custom SRSs
* Allow easy transformation between SRSs
* Allow SRSs that are not based on coordinates (for example: [what3words](https://what3words.com/) or [Geohash](https://en.wikipedia.org/wiki/Geohash))
* Allow usage of [selenographic coordinates](https://en.wikipedia.org/wiki/Selenographic_coordinates) and/or coordinates for other celestial bodies
* Allow local CRSs to be related to global CRSs (for instance by specifying a point of origin in terms of a broader SRS)
* Allow easy retrieval of the units of a CRS, to allow the specification of distance units to be used for interpretation of properties of geometric objects (for example size or spatial accuracy).

