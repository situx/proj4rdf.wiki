This is the proj4rdf wiki - a collection of background information for the project.

# CRS versus SRS
The terms Coordinate Reference System (CRS) and Spatial Reference System (SRS) are sometimes taken to be synonyms. But it is more useful to understand Coordinate Reference Systems as a special case of SRS.
The following defintions are copied from the glossary of terms of the GeoSPARQL 1.1 standard (currently in development):

**coordinate system:**
A coordinate system is a set of mathematical rules for specifying how coordinates are to be assigned to points.

**coordinate reference system:**
A coordinate reference system (CRS) is a _coordinate system_ that is related to an object by a _datum_.

**datum:**
A datum is a parameter or set of parameters that define the position of the origin, the scale, and the orientation of a _coordinate system_.

**discrete global grid system:**
A discrete global grid system (DGGS) is a _spatial reference system_ that represents the Earth, or any other globe-like object, with a tessellation of nested cells. Generally, a DGGS will exhaustively partition the globe in closely packed hierarchical tessellations, each cell representing a homogenous value, with a unique identifier or indexing that allows for linear ordering, parent-child operations, and nearest neighbour algebraic operations.

**spatial reference system:**
A spatial reference system (SRS) is a system for establishing spatial position. A spatial reference system can use geographic identifiers (place names, for example), coordinates (in which case it is a _coordinate reference system_), or identifiers with structured geometry (in which case it is a _discrete global grid system_).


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


# Possible requirements and use cases for a CRS ontology
* Support definition of dynamic CRSs
* Allow easy definition of custom CRSs
* Allow easy transformation between CRSs
* Allow SRSs that are not based on coordinates (for example: [what3words](https://what3words.com/) or [Geohash](https://en.wikipedia.org/wiki/Geohash))
* Allow usage of [selenographic coordinates](https://en.wikipedia.org/wiki/Selenographic_coordinates) and/or coordinates for other celestial bodies
* Allow local CRSs to be related to global CRSs (for instance by specifying a point of origin in terms of a broader SRS)
* Allow easy retrieval of the units of a CRS, to allow the specification of distance units to be used for interpretation of properties of geometric objects (for example size or spatial accuracy).
* An ontology based on ISO 19111: https://def.isotc211.org/ontologies/iso19111/

