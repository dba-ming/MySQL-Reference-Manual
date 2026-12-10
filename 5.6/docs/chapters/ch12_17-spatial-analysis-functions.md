# 12.17 Spatial Analysis Functions

> Chapter: Chapter 12 Functions and Operators | Source PDF pages: 1611–1632

• VERSION()
Returns a string that indicates the MySQL server version. The string uses the utf8 character set. The
value might have a suffix in addition to the version number. See the description of the version system
variable in Section 5.1.7, “Server System Variables”.
This function is unsafe for statement-based replication. A warning is logged if you use this function when
binlog_format is set to STATEMENT.
mysql> SELECT VERSION();
        -> '5.6.51-standard'

## 12.17 Spatial Analysis Functions

MySQL provides functions to perform various operations on spatial data. These functions can be grouped
into several major categories according to the type of operation they perform:
• Functions that create geometries in various formats (WKT, WKB, internal)
• Functions that convert geometries between formats
• Functions that access qualitative or quantitative properties of a geometry
• Functions that describe relations between two geometries
• Functions that create new geometries from existing ones
For general background about MySQL support for using spatial data, see Section 11.4, “Spatial Data
Types”.

### 12.17.1 Spatial Function Reference

The following table lists each spatial function and provides a short description of each one.
Table 12.21 Spatial Functions
Name
Description
Area()
Return Polygon or MultiPolygon area
AsBinary(), AsWKB()
Convert from internal geometry format to WKB
AsText(), AsWKT()
Convert from internal geometry format to WKT
Buffer()
Return geometry of points within given distance
from geometry
Centroid()
Return centroid as a point
Contains()
Whether MBR of one geometry contains MBR of
another
Crosses()
Whether one geometry crosses another
Dimension()
Dimension of geometry
Disjoint()
Whether MBRs of two geometries are disjoint
EndPoint()
End Point of LineString
Envelope()
Return MBR of geometry
Equals()
Whether MBRs of two geometries are equal
ExteriorRing()
Return exterior ring of Polygon

Name
Description
GeomCollFromText(),
GeometryCollectionFromText()
Return geometry collection from WKT
GeomCollFromWKB(),
GeometryCollectionFromWKB()
Return geometry collection from WKB
GeometryCollection()
Construct geometry collection from geometries
GeometryN()
Return N-th geometry from geometry collection
GeometryType()
Return name of geometry type
GeomFromText(), GeometryFromText()
Return geometry from WKT
GeomFromWKB(), GeometryFromWKB()
Return geometry from WKB
GLength()
Return length of LineString
InteriorRingN()
Return N-th interior ring of Polygon
Intersects()
Whether MBRs of two geometries intersect
IsClosed()
Whether a geometry is closed and simple
IsEmpty()
Whether a geometry is empty
IsSimple()
Whether a geometry is simple
LineFromText(), LineStringFromText()
Construct LineString from WKT
LineFromWKB(), LineStringFromWKB()
Construct LineString from WKB
LineString()
Construct LineString from Point values
MBRContains()
Whether MBR of one geometry contains MBR of
another
MBRDisjoint()
Whether MBRs of two geometries are disjoint
MBREqual()
Whether MBRs of two geometries are equal
MBRIntersects()
Whether MBRs of two geometries intersect
MBROverlaps()
Whether MBRs of two geometries overlap
MBRTouches()
Whether MBRs of two geometries touch
MBRWithin()
Whether MBR of one geometry is within MBR of
another
MLineFromText(),
MultiLineStringFromText()
Construct MultiLineString from WKT
MLineFromWKB(),
MultiLineStringFromWKB()
Construct MultiLineString from WKB
MPointFromText(), MultiPointFromText()
Construct MultiPoint from WKT
MPointFromWKB(), MultiPointFromWKB()
Construct MultiPoint from WKB
MPolyFromText(), MultiPolygonFromText()
Construct MultiPolygon from WKT
MPolyFromWKB(), MultiPolygonFromWKB()
Construct MultiPolygon from WKB
MultiLineString()
Contruct MultiLineString from LineString values
MultiPoint()
Construct MultiPoint from Point values
MultiPolygon()
Construct MultiPolygon from Polygon values
NumGeometries()
Return number of geometries in geometry collection

Name
Description
NumInteriorRings()
Return number of interior rings in Polygon
NumPoints()
Return number of points in LineString
Overlaps()
Whether MBRs of two geometries overlap
Point()
Construct Point from coordinates
PointFromText()
Construct Point from WKT
PointFromWKB()
Construct Point from WKB
PointN()
Return N-th point from LineString
PolyFromText(), PolygonFromText()
Construct Polygon from WKT
PolyFromWKB(), PolygonFromWKB()
Construct Polygon from WKB
Polygon()
Construct Polygon from LineString arguments
SRID()
Return spatial reference system ID for geometry
ST_Area()
Return Polygon or MultiPolygon area
ST_AsBinary(), ST_AsWKB()
Convert from internal geometry format to WKB
ST_AsText(), ST_AsWKT()
Convert from internal geometry format to WKT
ST_Buffer()
Return geometry of points within given distance
from geometry
ST_Centroid()
Return centroid as a point
ST_Contains()
Whether one geometry contains another
ST_Crosses()
Whether one geometry crosses another
ST_Difference()
Return point set difference of two geometries
ST_Dimension()
Dimension of geometry
ST_Disjoint()
Whether one geometry is disjoint from another
ST_Distance()
The distance of one geometry from another
ST_EndPoint()
End Point of LineString
ST_Envelope()
Return MBR of geometry
ST_Equals()
Whether one geometry is equal to another
ST_ExteriorRing()
Return exterior ring of Polygon
ST_GeomCollFromText(),
ST_GeometryCollectionFromText(),
ST_GeomCollFromTxt()
Return geometry collection from WKT
ST_GeomCollFromWKB(),
ST_GeometryCollectionFromWKB()
Return geometry collection from WKB
ST_GeometryN()
Return N-th geometry from geometry collection
ST_GeometryType()
Return name of geometry type
ST_GeomFromText(),
ST_GeometryFromText()
Return geometry from WKT
ST_GeomFromWKB(), ST_GeometryFromWKB()
Return geometry from WKB
ST_InteriorRingN()
Return N-th interior ring of Polygon
ST_Intersection()
Return point set intersection of two geometries

Name
Description
ST_Intersects()
Whether one geometry intersects another
ST_IsClosed()
Whether a geometry is closed and simple
ST_IsEmpty()
Whether a geometry is empty
ST_IsSimple()
Whether a geometry is simple
ST_LineFromText(),
ST_LineStringFromText()
Construct LineString from WKT
ST_LineFromWKB(),
ST_LineStringFromWKB()
Construct LineString from WKB
ST_NumGeometries()
Return number of geometries in geometry collection
ST_NumInteriorRing(),
ST_NumInteriorRings()
Return number of interior rings in Polygon
ST_NumPoints()
Return number of points in LineString
ST_Overlaps()
Whether one geometry overlaps another
ST_PointFromText()
Construct Point from WKT
ST_PointFromWKB()
Construct Point from WKB
ST_PointN()
Return N-th point from LineString
ST_PolyFromText(), ST_PolygonFromText()
Construct Polygon from WKT
ST_PolyFromWKB(), ST_PolygonFromWKB()
Construct Polygon from WKB
ST_SRID()
Return spatial reference system ID for geometry
ST_StartPoint()
Start Point of LineString
ST_SymDifference()
Return point set symmetric difference of two
geometries
ST_Touches()
Whether one geometry touches another
ST_Union()
Return point set union of two geometries
ST_Within()
Whether one geometry is within another
ST_X()
Return X coordinate of Point
ST_Y()
Return Y coordinate of Point
StartPoint()
Start Point of LineString
Touches()
Whether one geometry touches another
Within()
Whether MBR of one geometry is within MBR of
another
X()
Return X coordinate of Point
Y()
Return Y coordinate of Point

### 12.17.2 Argument Handling by Spatial Functions

Spatial values, or geometries, have the properties described in Section 11.4.2.2, “Geometry Class”. The
following discussion lists general spatial function argument-handling characteristics. Specific functions or
groups of functions may have additional or different argument-handling characteristics, as discussed in the
sections where those function descriptions occur. Where that is true, those descriptions take precedence
over the general discussion here.

Spatial functions are defined only for valid geometry values. If an invalid geometry is passed to a spatial
function, the result is undefined.
The spatial reference identifier (SRID) of a geometry identifies the coordinate space in which the geometry
is defined. In MySQL, the SRID value is an integer associated with the geometry value. The maximum
usable SRID value is 232−1. If a larger value is given, only the lower 32 bits are used.
Geometry values produced by any spatial function inherit the SRID of the geometry arguments.

### 12.17.3 Functions That Create Geometry Values from WKT Values

These functions take as arguments a Well-Known Text (WKT) representation and, optionally, a spatial
reference system identifier (SRID). They return the corresponding geometry.
GeomFromText() and ST_GeomFromText() accept a WKT value of any geometry type as their first
argument. Other functions provide type-specific construction functions for construction of geometry values
of each geometry type.
For a description of WKT format, see Well-Known Text (WKT) Format.
• GeomCollFromText(wkt [, srid]), GeometryCollectionFromText(wkt [, srid])
ST_GeomCollFromText(), ST_GeometryCollectionFromText(), GeomCollFromText(),
and GeometryCollectionFromText() are synonyms. For more information, see the description of
ST_GeomCollFromText().
• GeomFromText(wkt [, srid]), GeometryFromText(wkt [, srid])
ST_GeomFromText(), ST_GeometryFromText(), GeomFromText(), and GeometryFromText()
are synonyms. For more information, see the description of ST_GeomFromText().
• LineFromText(wkt [, srid]), LineStringFromText(wkt [, srid])
ST_LineFromText(), ST_LineStringFromText(), LineFromText(), and
LineStringFromText() are synonyms. For more information, see the description of
ST_LineFromText().
• MLineFromText(wkt [, srid]), MultiLineStringFromText(wkt [, srid])
Constructs a MultiLineString value using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
• MPointFromText(wkt [, srid]), MultiPointFromText(wkt [, srid])
Constructs a MultiPoint value using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
• MPolyFromText(wkt [, srid]), MultiPolygonFromText(wkt [, srid])
Constructs a MultiPolygon value using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
• PointFromText(wkt [, srid])
ST_PointFromText() and PointFromText() are synonyms. For more information, see the
description of ST_PointFromText().

• PolyFromText(wkt [, srid]), PolygonFromText(wkt [, srid])
ST_PolyFromText(), ST_PolygonFromText(), PolyFromText(), and PolygonFromText() are
synonyms. For more information, see the description of ST_PolyFromText().
• ST_GeomCollFromText(wkt [, srid]), ST_GeometryCollectionFromText(wkt [, srid])
Constructs a GeometryCollection value using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
mysql> SET @g = "MULTILINESTRING((10 10, 11 11), (9 9, 10 10))";
mysql> SELECT ST_AsText(ST_GeomCollFromText(@g));
+--------------------------------------------+
| ST_AsText(ST_GeomCollFromText(@g))         |
+--------------------------------------------+
| MULTILINESTRING((10 10,11 11),(9 9,10 10)) |
+--------------------------------------------+
ST_GeomCollFromText(), ST_GeometryCollectionFromText(), GeomCollFromText(), and
GeometryCollectionFromText() are synonyms.
• ST_GeomFromText(wkt [, srid]), ST_GeometryFromText(wkt [, srid])
Constructs a geometry value of any type using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
ST_GeomFromText(), ST_GeometryFromText(), GeomFromText(), and GeometryFromText()
are synonyms.
• ST_LineFromText(wkt [, srid]), ST_LineStringFromText(wkt [, srid])
Constructs a LineString value using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
ST_LineFromText(), ST_LineStringFromText(), LineFromText(), and
LineStringFromText() are synonyms.
• ST_PointFromText(wkt [, srid])
Constructs a Point value using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
ST_PointFromText() and PointFromText() are synonyms.
• ST_PolyFromText(wkt [, srid]), ST_PolygonFromText(wkt [, srid])
Constructs a Polygon value using its WKT representation and SRID.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
ST_PolyFromText(), ST_PolygonFromText(), PolyFromText(), and PolygonFromText() are
synonyms.

### 12.17.4 Functions That Create Geometry Values from WKB Values

These functions take as arguments a BLOB containing a Well-Known Binary (WKB) representation and,
optionally, a spatial reference system identifier (SRID). They return the corresponding geometry.
GeomFromWKB() and ST_GeomFromWKB() accept a WKB value of any geometry type as their first
argument. Other functions provide type-specific construction functions for construction of geometry values
of each geometry type.
These functions also accept geometry objects as returned by the functions in Section 12.17.5, “MySQL-
Specific Functions That Create Geometry Values”. Thus, those functions may be used to provide the first
argument to the functions in this section.
For a description of WKB format, see Well-Known Binary (WKB) Format.
• GeomCollFromWKB(wkb [, srid]), GeometryCollectionFromWKB(wkb [, srid])
ST_GeomCollFromWKB(), ST_GeometryCollectionFromWKB(), GeomCollFromWKB(), and
GeometryCollectionFromWKB() are synonyms. For more information, see the description of
ST_GeomCollFromWKB().
• GeomFromWKB(wkb [, srid]), GeometryFromWKB(wkb [, srid])
ST_GeomFromWKB(), ST_GeometryFromWKB(), GeomFromWKB(), and GeometryFromWKB() are
synonyms. For more information, see the description of ST_GeomFromWKB().
• LineFromWKB(wkb [, srid]), LineStringFromWKB(wkb [, srid])
ST_LineFromWKB(), ST_LineStringFromWKB(), LineFromWKB(), and LineStringFromWKB()
are synonyms. For more information, see the description of ST_LineFromWKB().
• MLineFromWKB(wkb [, srid]), MultiLineStringFromWKB(wkb [, srid])
Constructs a MultiLineString value using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
• MPointFromWKB(wkb [, srid]), MultiPointFromWKB(wkb [, srid])
Constructs a MultiPoint value using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
• MPolyFromWKB(wkb [, srid]), MultiPolygonFromWKB(wkb [, srid])
Constructs a MultiPolygon value using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
• PointFromWKB(wkb [, srid])
ST_PointFromWKB() and PointFromWKB() are synonyms. For more information, see the description
of ST_PointFromWKB().
• PolyFromWKB(wkb [, srid]), PolygonFromWKB(wkb [, srid])
ST_PolyFromWKB(), ST_PolygonFromWKB(), PolyFromWKB(), and PolygonFromWKB() are
synonyms. For more information, see the description of ST_PolyFromWKB().

• ST_GeomCollFromWKB(wkb [, srid]), ST_GeometryCollectionFromWKB(wkb [, srid])
Constructs a GeometryCollection value using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
ST_GeomCollFromWKB(), ST_GeometryCollectionFromWKB(), GeomCollFromWKB(), and
GeometryCollectionFromWKB() are synonyms.
• ST_GeomFromWKB(wkb [, srid]), ST_GeometryFromWKB(wkb [, srid])
Constructs a geometry value of any type using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
ST_GeomFromWKB(), ST_GeometryFromWKB(), GeomFromWKB(), and GeometryFromWKB() are
synonyms.
• ST_LineFromWKB(wkb [, srid]), ST_LineStringFromWKB(wkb [, srid])
Constructs a LineString value using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
ST_LineFromWKB(), ST_LineStringFromWKB(), LineFromWKB(), and LineStringFromWKB()
are synonyms.
• ST_PointFromWKB(wkb [, srid])
Constructs a Point value using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
ST_PointFromWKB() and PointFromWKB() are synonyms.
• ST_PolyFromWKB(wkb [, srid]), ST_PolygonFromWKB(wkb [, srid])
Constructs a Polygon value using its WKB representation and SRID.
The result is NULL if the WKB or SRID argument is NULL.
ST_PolyFromWKB(), ST_PolygonFromWKB(), PolyFromWKB(), and PolygonFromWKB() are
synonyms.

### 12.17.5 MySQL-Specific Functions That Create Geometry Values

MySQL provides a set of useful nonstandard functions for creating geometry values. The functions
described in this section are MySQL extensions to the OpenGIS specification.
These functions produce geometry objects from either WKB values or geometry objects as arguments. If
any argument is not a proper WKB or geometry representation of the proper object type, the return value is
NULL.
For example, you can insert the geometry return value from Point() directly into a POINT column:
INSERT INTO t1 (pt_col) VALUES(Point(1,2));
• GeometryCollection(g [, g] ...)

Constructs a GeometryCollection value from the geometry arguments.
If an argument contains a nonsupported geometry, the return value is NULL.
• LineString(pt [, pt] ...)
Constructs a LineString value from a number of Point or WKB Point arguments. If the number of
arguments is less than two, the return value is NULL.
• MultiLineString(ls [, ls] ...)
Constructs a MultiLineString value using LineString or WKB LineString arguments.
• MultiPoint(pt [, pt2] ...)
Constructs a MultiPoint value using Point or WKB Point arguments.
• MultiPolygon(poly [, poly] ...)
Constructs a MultiPolygon value from a set of Polygon or WKB Polygon arguments.
• Point(x, y)
Constructs a Point using its coordinates.
• Polygon(ls [, ls] ...)
Constructs a Polygon value from a number of LineString or WKB LineString arguments. If any
argument does not represent a LinearRing (that is, not a closed and simple LineString), the return
value is NULL.

### 12.17.6 Geometry Format Conversion Functions

MySQL supports the functions listed in this section for converting geometry values from internal geometry
format to WKT or WKB format.
There are also functions to convert a string from WKT or WKB format to internal geometry format. See
Section 12.17.3, “Functions That Create Geometry Values from WKT Values”, and Section 12.17.4,
“Functions That Create Geometry Values from WKB Values”.
• AsBinary(g), AsWKB(g)
ST_AsBinary(), ST_AsWKB(), AsBinary(), and AsWKB() are synonyms. For more information, see
the description of ST_AsBinary().
• AsText(g), AsWKT(g)
ST_AsText(), ST_AsWKT(), AsText(), and AsWKT() are synonyms. For more information, see the
description of ST_AsText().
• ST_AsBinary(g), ST_AsWKB(g)
Converts a value in internal geometry format to its WKB representation and returns the binary result.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
SELECT ST_AsBinary(g) FROM geom;
ST_AsBinary(), ST_AsWKB(), AsBinary(), and AsWKB() are synonyms.

• ST_AsText(g), ST_AsWKT(g)
Converts a value in internal geometry format to its WKT representation and returns the string result.
The result is NULL if the geometry argument is NULL or not a syntactically well-formed geometry.
mysql> SET @g = 'LineString(1 1,2 2,3 3)';
mysql> SELECT ST_AsText(ST_GeomFromText(@g));
+--------------------------------+
| ST_AsText(ST_GeomFromText(@g)) |
+--------------------------------+
| LINESTRING(1 1,2 2,3 3)        |
+--------------------------------+
ST_AsText(), ST_AsWKT(), AsText(), and AsWKT() are synonyms.

### 12.17.7 Geometry Property Functions

Each function that belongs to this group takes a geometry value as its argument and returns some
quantitative or qualitative property of the geometry. Some functions restrict their argument type. Such
functions return NULL if the argument is of an incorrect geometry type. For example, the ST_Area()
polygon function returns NULL if the object type is neither Polygon nor MultiPolygon.

#### 12.17.7.1 General Geometry Property Functions

The functions listed in this section do not restrict their argument and accept a geometry value of any type.
• Dimension(g)
ST_Dimension() and Dimension() are synonyms. For more information, see the description of
ST_Dimension().
• Envelope(g)
ST_Envelope() and Envelope() are synonyms. For more information, see the description of
ST_Envelope().
• GeometryType(g)
ST_GeometryType() and GeometryType() are synonyms. For more information, see the description
of ST_GeometryType().
• IsEmpty(g)
ST_IsEmpty() and IsEmpty() are synonyms. For more information, see the description of
ST_IsEmpty().
• IsSimple(g)
ST_IsSimple() and IsSimple() are synonyms. For more information, see the description of
ST_IsSimple().
• SRID(g)
ST_SRID() and SRID() are synonyms. For more information, see the description of ST_SRID().
• ST_Dimension(g)

Returns the inherent dimension of the geometry value g, or NULL if the argument is NULL. The
dimension can be −1, 0, 1, or 2. The meaning of these values is given in Section 11.4.2.2, “Geometry
Class”.
mysql> SELECT ST_Dimension(ST_GeomFromText('LineString(1 1,2 2)'));
+------------------------------------------------------+
| ST_Dimension(ST_GeomFromText('LineString(1 1,2 2)')) |
+------------------------------------------------------+
|                                                    1 |
+------------------------------------------------------+
ST_Dimension() and Dimension() are synonyms.
• ST_Envelope(g)
Returns the minimum bounding rectangle (MBR) for the geometry value g, or NULL if the argument is
NULL. The result is returned as a Polygon value that is defined by the corner points of the bounding
box:
POLYGON((MINX MINY, MAXX MINY, MAXX MAXY, MINX MAXY, MINX MINY))
mysql> SELECT ST_AsText(ST_Envelope(ST_GeomFromText('LineString(1 1,2 2)')));
+----------------------------------------------------------------+
| ST_AsText(ST_Envelope(ST_GeomFromText('LineString(1 1,2 2)'))) |
+----------------------------------------------------------------+
| POLYGON((1 1,2 1,2 2,1 2,1 1))                                 |
+----------------------------------------------------------------+
ST_Envelope() and Envelope() are synonyms.
• ST_GeometryType(g)
Returns a binary string indicating the name of the geometry type of which the geometry instance g is a
member, or NULL if the argument is NULL. The name corresponds to one of the instantiable Geometry
subclasses.
mysql> SELECT ST_GeometryType(ST_GeomFromText('POINT(1 1)'));
+------------------------------------------------+
| ST_GeometryType(ST_GeomFromText('POINT(1 1)')) |
+------------------------------------------------+
| POINT                                          |
+------------------------------------------------+
ST_GeometryType() and GeometryType() are synonyms.
• ST_IsEmpty(g)
This function is a placeholder that returns 0 for any valid geometry value, 1 for any invalid geometry
value, or NULL if the argument is NULL.
MySQL does not support GIS EMPTY values such as POINT EMPTY.
ST_IsEmpty() and IsEmpty() are synonyms.

• ST_IsSimple(g)
Returns 1 if the geometry value g has no anomalous geometric points, such as self-intersection or self-
tangency. ST_IsSimple() returns 0 if the argument is not simple, and NULL if the argument is NULL.
The descriptions of the instantiable geometric classes given under Section 11.4.2, “The OpenGIS
Geometry Model” includes the specific conditions that cause class instances to be classified as not
simple.
ST_IsSimple() and IsSimple() are synonyms.
• ST_SRID(g)
Returns an integer indicating the spatial reference system ID associated with the geometry value g, or
NULL if the argument is NULL.
mysql> SELECT ST_SRID(ST_GeomFromText('LineString(1 1,2 2)',101));
+-----------------------------------------------------+
| ST_SRID(ST_GeomFromText('LineString(1 1,2 2)',101)) |
+-----------------------------------------------------+
|                                                 101 |
+-----------------------------------------------------+
ST_SRID() and SRID() are synonyms.

#### 12.17.7.2 Point Property Functions

A Point consists of X and Y coordinates, which may be obtained using the following functions:
• ST_X(p)
Returns the X-coordinate value for the Point object p as a double-precision number.
mysql> SELECT ST_X(Point(56.7, 53.34));
+--------------------------+
| ST_X(Point(56.7, 53.34)) |
+--------------------------+
|                     56.7 |
+--------------------------+
ST_X() and X() are synonyms.
• ST_Y(p)
Returns the Y-coordinate value for the Point object p as a double-precision number.
mysql> SELECT ST_Y(Point(56.7, 53.34));
+--------------------------+
| ST_Y(Point(56.7, 53.34)) |
+--------------------------+
|                    53.34 |
+--------------------------+
ST_Y() and Y() are synonyms.
• X(p)
ST_X() and X() are synonyms. For more information, see the description of ST_X().
• Y(p)
ST_Y() and Y() are synonyms. For more information, see the description of ST_Y().

#### 12.17.7.3 LineString and MultiLineString Property Functions

A LineString consists of Point values. You can extract particular points of a LineString, count the
number of points that it contains, or obtain its length.
Some functions in this section also work for MultiLineString values.
• EndPoint(ls)
ST_EndPoint() and EndPoint() are synonyms. For more information, see the description of
ST_EndPoint().
• GLength(ls)
Returns a double-precision number indicating the length of the LineString or MultiLineString
value ls in its associated spatial reference. The length of a MultiLineString value is equal to the
sum of the lengths of its elements. If the argument is NULL or an empty geometry, the return value is
NULL.
mysql> SET @ls = 'LineString(1 1,2 2,3 3)';
mysql> SELECT GLength(GeomFromText(@ls));
+----------------------------+
| GLength(GeomFromText(@ls)) |
+----------------------------+
|         2.8284271247461903 |
+----------------------------+
mysql> SET @mls = 'MultiLineString((1 1,2 2,3 3),(4 4,5 5))';
mysql> SELECT GLength(GeomFromText(@mls));
+-----------------------------+
| GLength(GeomFromText(@mls)) |
+-----------------------------+
|           4.242640687119286 |
+-----------------------------+
GLength() is a nonstandard name. It corresponds to the OpenGIS Length() function. (There is an
existing SQL function Length() that calculates the length of string values.)
• IsClosed(ls)
ST_IsClosed() and IsClosed() are synonyms. For more information, see the description of
ST_IsClosed().
• NumPoints(ls)
ST_NumPoints() and NumPoints() are synonyms. For more information, see the description of
ST_NumPoints().
• PointN(ls, N)
ST_PointN() and PointN() are synonyms. For more information, see the description of
ST_PointN().
• ST_EndPoint(ls)
Returns the Point that is the endpoint of the LineString value ls. If the argument is NULL or an
empty geometry, the return value is NULL.
mysql> SET @ls = 'LineString(1 1,2 2,3 3)';
mysql> SELECT ST_AsText(ST_EndPoint(ST_GeomFromText(@ls)));
+----------------------------------------------+

| ST_AsText(ST_EndPoint(ST_GeomFromText(@ls))) |
+----------------------------------------------+
| POINT(3 3)                                   |
+----------------------------------------------+
ST_EndPoint() and EndPoint() are synonyms.
• ST_IsClosed(ls)
For a LineString value ls, ST_IsClosed() returns 1 if ls is closed (that is, its ST_StartPoint()
and ST_EndPoint() values are the same). If the argument is NULL or an empty geometry, the return
value is NULL.
For a MultiLineString value ls, ST_IsClosed() returns 1 if ls is closed (that is, the
ST_StartPoint() and ST_EndPoint() values are the same for each LineString in ls).
ST_IsClosed() returns 0 if ls is not closed.
mysql> SET @ls1 = 'LineString(1 1,2 2,3 3,2 2)';
mysql> SET @ls2 = 'LineString(1 1,2 2,3 3,1 1)';
mysql> SELECT ST_IsClosed(ST_GeomFromText(@ls1));
+------------------------------------+
| ST_IsClosed(ST_GeomFromText(@ls1)) |
+------------------------------------+
|                                  0 |
+------------------------------------+
mysql> SELECT ST_IsClosed(ST_GeomFromText(@ls2));
+------------------------------------+
| ST_IsClosed(ST_GeomFromText(@ls2)) |
+------------------------------------+
|                                  1 |
+------------------------------------+
mysql> SET @ls3 = 'MultiLineString((1 1,2 2,3 3),(4 4,5 5))';
mysql> SELECT ST_IsClosed(ST_GeomFromText(@ls3));
+------------------------------------+
| ST_IsClosed(ST_GeomFromText(@ls3)) |
+------------------------------------+
|                                  0 |
+------------------------------------+
ST_IsClosed() and IsClosed() are synonyms.
• ST_NumPoints(ls)
Returns the number of Point objects in the LineString value ls. If the argument is NULL or an empty
geometry, the return value is NULL.
mysql> SET @ls = 'LineString(1 1,2 2,3 3)';
mysql> SELECT ST_NumPoints(ST_GeomFromText(@ls));
+------------------------------------+
| ST_NumPoints(ST_GeomFromText(@ls)) |
+------------------------------------+
|                                  3 |
+------------------------------------+
ST_NumPoints() and NumPoints() are synonyms.

• ST_PointN(ls, N)
Returns the N-th Point in the Linestring value ls. Points are numbered beginning with 1. If any
argument is NULL or the geometry argument is an empty geometry, the return value is NULL.
mysql> SET @ls = 'LineString(1 1,2 2,3 3)';
mysql> SELECT ST_AsText(ST_PointN(ST_GeomFromText(@ls),2));
+----------------------------------------------+
| ST_AsText(ST_PointN(ST_GeomFromText(@ls),2)) |
+----------------------------------------------+
| POINT(2 2)                                   |
+----------------------------------------------+
ST_PointN() and PointN() are synonyms.
• ST_StartPoint(ls)
Returns the Point that is the start point of the LineString value ls. If the argument is NULL or an
empty geometry, the return value is NULL.
mysql> SET @ls = 'LineString(1 1,2 2,3 3)';
mysql> SELECT ST_AsText(ST_StartPoint(ST_GeomFromText(@ls)));
+------------------------------------------------+
| ST_AsText(ST_StartPoint(ST_GeomFromText(@ls))) |
+------------------------------------------------+
| POINT(1 1)                                     |
+------------------------------------------------+
ST_StartPoint() and StartPoint() are synonyms.
• StartPoint(ls)
ST_StartPoint() and StartPoint() are synonyms. For more information, see the description of
ST_StartPoint().

#### 12.17.7.4 Polygon and MultiPolygon Property Functions

Functions in this section return properties of Polygon or MultiPolygon values.
• Area({poly|mpoly})
ST_Area() and Area() are synonyms. For more information, see the description of ST_Area().
• Centroid({poly|mpoly})
ST_Centroid() and Centroid() are synonyms. For more information, see the description of
ST_Centroid().
• ExteriorRing(poly)
ST_ExteriorRing() and ExteriorRing() are synonyms. For more information, see the description
of ST_ExteriorRing().
• InteriorRingN(poly, N)
ST_InteriorRingN() and InteriorRingN() are synonyms. For more information, see the
description of ST_InteriorRingN().
• NumInteriorRings(poly)

ST_NumInteriorRings() and NumInteriorRings() are synonyms. For more information, see the
description of ST_NumInteriorRings().
• ST_Area({poly|mpoly})
Returns a double-precision number indicating the area of the Polygon or MultiPolygon argument,
as measured in its spatial reference system. For arguments of dimension 0 or 1, the result is 0. If the
argument is an empty geometry the return value is 0. If the argument is NULL the return value is NULL.
mysql> SET @poly =
       'Polygon((0 0,0 3,3 0,0 0),(1 1,1 2,2 1,1 1))';
mysql> SELECT ST_Area(ST_GeomFromText(@poly));
+---------------------------------+
| ST_Area(ST_GeomFromText(@poly)) |
+---------------------------------+
|                               4 |
+---------------------------------+
mysql> SET @mpoly =
       'MultiPolygon(((0 0,0 3,3 3,3 0,0 0),(1 1,1 2,2 2,2 1,1 1)))';
mysql> SELECT ST_Area(ST_GeomFromText(@mpoly));
+----------------------------------+
| ST_Area(ST_GeomFromText(@mpoly)) |
+----------------------------------+
|                                8 |
+----------------------------------+
ST_Area() and Area() are synonyms.
• ST_Centroid({poly|mpoly})
Returns the mathematical centroid for the Polygon or MultiPolygon argument as a Point. The
result is not guaranteed to be on the MultiPolygon. If the argument is NULL or an empty geometry, the
return value is NULL.
mysql> SET @poly =
       ST_GeomFromText('POLYGON((0 0,10 0,10 10,0 10,0 0),(5 5,7 5,7 7,5 7,5 5))');
mysql> SELECT GeometryType(@poly),ST_AsText(ST_Centroid(@poly));
+---------------------+--------------------------------------------+
| GeometryType(@poly) | ST_AsText(ST_Centroid(@poly))              |
+---------------------+--------------------------------------------+
| POLYGON             | POINT(4.958333333333333 4.958333333333333) |
+---------------------+--------------------------------------------+
ST_Centroid() and Centroid() are synonyms.
• ST_ExteriorRing(poly)
Returns the exterior ring of the Polygon value poly as a LineString. If the argument is NULL or an
empty geometry, the return value is NULL.
mysql> SET @poly =
       'Polygon((0 0,0 3,3 3,3 0,0 0),(1 1,1 2,2 2,2 1,1 1))';
mysql> SELECT ST_AsText(ST_ExteriorRing(ST_GeomFromText(@poly)));
+----------------------------------------------------+
| ST_AsText(ST_ExteriorRing(ST_GeomFromText(@poly))) |
+----------------------------------------------------+
| LINESTRING(0 0,0 3,3 3,3 0,0 0)                    |
+----------------------------------------------------+
ST_ExteriorRing() and ExteriorRing() are synonyms.

• ST_InteriorRingN(poly, N)
Returns the N-th interior ring for the Polygon value poly as a LineString. Rings are numbered
beginning with 1. If the argument is NULL or an empty geometry, the return value is NULL.
mysql> SET @poly =
       'Polygon((0 0,0 3,3 3,3 0,0 0),(1 1,1 2,2 2,2 1,1 1))';
mysql> SELECT ST_AsText(ST_InteriorRingN(ST_GeomFromText(@poly),1));
+-------------------------------------------------------+
| ST_AsText(ST_InteriorRingN(ST_GeomFromText(@poly),1)) |
+-------------------------------------------------------+
| LINESTRING(1 1,1 2,2 2,2 1,1 1)                       |
+-------------------------------------------------------+
ST_InteriorRingN() and InteriorRingN() are synonyms.
• ST_NumInteriorRings(poly)
Returns the number of interior rings in the Polygon value poly. If the argument is NULL or an empty
geometry, the return value is NULL.
mysql> SET @poly =
       'Polygon((0 0,0 3,3 3,3 0,0 0),(1 1,1 2,2 2,2 1,1 1))';
mysql> SELECT ST_NumInteriorRings(ST_GeomFromText(@poly));
+---------------------------------------------+
| ST_NumInteriorRings(ST_GeomFromText(@poly)) |
+---------------------------------------------+
|                                           1 |
+---------------------------------------------+
ST_NumInteriorRings() and NumInteriorRings() are synonyms.

#### 12.17.7.5 GeometryCollection Property Functions

These functions return properties of GeometryCollection values.
• GeometryN(gc, N)
ST_GeometryN() and GeometryN() are synonyms. For more information, see the description of
ST_GeometryN().
• NumGeometries(gc)
ST_NumGeometries() and NumGeometries() are synonyms. For more information, see the
description of ST_NumGeometries().
• ST_GeometryN(gc, N)
Returns the N-th geometry in the GeometryCollection value gc. Geometries are numbered
beginning with 1. If any argument is NULL or the geometry argument is an empty geometry, the return
value is NULL.
mysql> SET @gc = 'GeometryCollection(Point(1 1),LineString(2 2, 3 3))';
mysql> SELECT ST_AsText(ST_GeometryN(ST_GeomFromText(@gc),1));
+-------------------------------------------------+
| ST_AsText(ST_GeometryN(ST_GeomFromText(@gc),1)) |
+-------------------------------------------------+
| POINT(1 1)                                      |
+-------------------------------------------------+
ST GeometryN() and GeometryN() are synonyms

• ST_NumGeometries(gc)
Returns the number of geometries in the GeometryCollection value gc. If the argument is NULL or
an empty geometry, the return value is NULL.
mysql> SET @gc = 'GeometryCollection(Point(1 1),LineString(2 2, 3 3))';
mysql> SELECT ST_NumGeometries(ST_GeomFromText(@gc));
+----------------------------------------+
| ST_NumGeometries(ST_GeomFromText(@gc)) |
+----------------------------------------+
|                                      2 |
+----------------------------------------+
ST_NumGeometries() and NumGeometries() are synonyms.

### 12.17.8 Spatial Operator Functions

OpenGIS proposes a number of functions that can produce geometries. They are designed to implement
spatial operators.
In addition, Section 12.17.7, “Geometry Property Functions”, discusses several functions that construct
new geometries from existing ones. See that section for descriptions of these functions:
• ST_Envelope(g)
• StartPoint(ls)
• ST_EndPoint(ls)
• ST_PointN(ls, N)
• ST_ExteriorRing(poly)
• ST_InteriorRingN(poly, N)
• ST_GeometryN(gc, N)
These spatial operator functions are available:
• Buffer(g, d)
ST_Buffer() and Buffer() are synonyms. For more information, see the description of
ST_Buffer().
• ST_Buffer(g, d)
Returns a geometry that represents all points whose distance from the geometry value g is less than or
equal to a distance of d, or NULL if any argument is NULL.
ST_Buffer() supports negative distances for polygons, multipolygons, and geometry collections
containing polygons or multipolygons. For point, multipoint, linestring, multilinestring, and geometry
collections not containing any polygons or multipolygons, ST_Buffer() with a negative distance returns
NULL.
ST_Buffer() and Buffer() are synonyms.
• ST_Difference(g1, g2)
Returns a geometry that represents the point set difference of the geometry values g1 and g2. If any
argument is NULL, the return value is NULL.

mysql> SET @g1 = Point(1,1), @g2 = Point(2,2);
mysql> SELECT ST_AsText(ST_Difference(@g1, @g2));
+------------------------------------+
| ST_AsText(ST_Difference(@g1, @g2)) |
+------------------------------------+
| POINT(1 1)                         |
+------------------------------------+
• ST_Intersection(g1, g2)
Returns a geometry that represents the point set intersection of the geometry values g1 and g2. If any
argument is NULL, the return value is NULL.
mysql> SET @g1 = ST_GeomFromText('LineString(1 1, 3 3)');
mysql> SET @g2 = ST_GeomFromText('LineString(1 3, 3 1)');
mysql> SELECT ST_AsText(ST_Intersection(@g1, @g2));
+--------------------------------------+
| ST_AsText(ST_Intersection(@g1, @g2)) |
+--------------------------------------+
| POINT(2 2)                           |
+--------------------------------------+
• ST_SymDifference(g1, g2)
Returns a geometry that represents the point set symmetric difference of the geometry values g1 and
g2, which is defined as:
g1 symdifference g2 := (g1 union g2) difference (g1 intersection g2)
Or, in function call notation:
ST_SymDifference(g1, g2) = ST_Difference(ST_Union(g1, g2), ST_Intersection(g1, g2))
If any argument is NULL, the return value is NULL.
mysql> SET @g1 = Point(1,1), @g2 = Point(2,2);
mysql> SELECT ST_AsText(ST_SymDifference(@g1, @g2));
+---------------------------------------+
| ST_AsText(ST_SymDifference(@g1, @g2)) |
+---------------------------------------+
| MULTIPOINT(1 1,2 2)                   |
+---------------------------------------+
• ST_Union(g1, g2)
Returns a geometry that represents the point set union of the geometry values g1 and g2. If any
argument is NULL, the return value is NULL.
mysql> SET @g1 = ST_GeomFromText('LineString(1 1, 3 3)');
mysql> SET @g2 = ST_GeomFromText('LineString(1 3, 3 1)');
mysql> SELECT ST_AsText(ST_Union(@g1, @g2));
+--------------------------------------+
| ST_AsText(ST_Union(@g1, @g2))        |
+--------------------------------------+
| MULTILINESTRING((1 1,3 3),(3 1,1 3)) |
+--------------------------------------+

### 12.17.9 Functions That Test Spatial Relations Between Geometry Objects

The functions described in this section take two geometries as arguments and return a qualitative or
quantitative relation between them.

MySQL implements two sets of functions using function names defined by the OpenGIS specification. One
set tests the relationship between two geometry values using precise object shapes, the other set uses
object minimum bounding rectangles (MBRs).
There is also a MySQL-specific set of MBR-based functions available to test the relationship between two
geometry values.

#### 12.17.9.1 Spatial Relation Functions That Use Object Shapes

The OpenGIS specification defines the following functions to test the relationship between two geometry
values g1 and g2, using precise object shapes. The return values 1 and 0 indicate true and false,
respectively, except for ST_Distance(), which returns distance values.
• ST_Contains(g1, g2)
Returns 1 or 0 to indicate whether g1 completely contains g2. This tests the opposite relationship as
ST_Within().
• Crosses(g1, g2)
ST_Crosses() and Crosses() are synonyms. For more information, see the description of
ST_Crosses().
• ST_Crosses(g1, g2)
The term spatially crosses denotes a spatial relation between two given geometries that has the
following properties:
• The two geometries intersect.
• Their intersection results in a geometry that has a dimension that is one less than the maximum
dimension of the two given geometries.
• Their intersection is not equal to either of the two given geometries.
This function returns 1 or 0 to indicate whether g1 spatially crosses g2. If g1 is a Polygon or a
MultiPolygon, or if g2 is a Point or a MultiPoint, the return value is NULL.
ST_Crosses() and Crosses() are synonyms.
• ST_Disjoint(g1, g2)
Returns 1 or 0 to indicate whether g1 is spatially disjoint from (does not intersect) g2.
• ST_Distance(g1, g2)
Returns the distance between g1 and g2.
mysql> SET @g1 = Point(1,1);
mysql> SET @g2 = Point(2,2);
mysql> SELECT ST_Distance(@g1, @g2);
+-----------------------+
| ST_Distance(@g1, @g2) |
+-----------------------+
|    1.4142135623730951 |
+-----------------------+
• ST_Equals(g1, g2)
Returns 1 or 0 to indicate whether g1 is spatially equal to g2.

mysql> SET @g1 = Point(1,1), @g2 = Point(2,2);
mysql> SELECT ST_Equals(@g1, @g1), ST_Equals(@g1, @g2);
+---------------------+---------------------+
| ST_Equals(@g1, @g1) | ST_Equals(@g1, @g2) |
+---------------------+---------------------+
|                   1 |                   0 |
+---------------------+---------------------+
• ST_Intersects(g1, g2)
Returns 1 or 0 to indicate whether g1 spatially intersects g2.
• ST_Overlaps(g1, g2)
Two geometries spatially overlap if they intersect and their intersection results in a geometry of the same
dimension but not equal to either of the given geometries.
This function returns 1 or 0 to indicate whether g1 spatially overlaps g2.
• ST_Touches(g1, g2)
Two geometries spatially touch if their interiors do not intersect, but the boundary of one of the
geometries intersects either the boundary or the interior of the other.
This function returns 1 or 0 to indicate whether g1 spatially touches g2.
ST_Touches() and Touches() are synonyms.
• ST_Within(g1, g2)
Returns 1 or 0 to indicate whether g1 is spatially within g2. This tests the opposite relationship as
ST_Contains().
• Touches(g1, g2)
ST_Touches() and Touches() are synonyms. For more information, see the description of
ST_Touches().

#### 12.17.9.2 Spatial Relation Functions That Use Minimum Bounding Rectangles

MySQL provides several MySQL-specific functions that test the relationship between minimum bounding
rectangles (MBRs) of two geometries g1 and g2. The return values 1 and 0 indicate true and false,
respectively.
A corresponding set of MBR functions defined according to the OpenGIS specification is described later in
this section.
• MBRContains(g1, g2)
Returns 1 or 0 to indicate whether the minimum bounding rectangle of g1 contains the minimum
bounding rectangle of g2. This tests the opposite relationship as MBRWithin().
mysql> SET @g1 = ST_GeomFromText('Polygon((0 0,0 3,3 3,3 0,0 0))');
mysql> SET @g2 = ST_GeomFromText('Point(1 1)');
mysql> SELECT MBRContains(@g1,@g2), MBRWithin(@g2,@g1);
+----------------------+--------------------+
| MBRContains(@g1,@g2) | MBRWithin(@g2,@g1) |
+----------------------+--------------------+
|                    1 |                  1 |
+----------------------+--------------------+

MBRContains() and Contains() are synonyms.
• MBRDisjoint(g1, g2)
Returns 1 or 0 to indicate whether the minimum bounding rectangles of the two geometries g1 and g2
are disjoint (do not intersect).
MBRDisjoint() and Disjoint() are synonyms.
• MBREqual(g1, g2)
Returns 1 or 0 to indicate whether the minimum bounding rectangles of the two geometries g1 and g2
are the same.
• MBRIntersects(g1, g2)
Returns 1 or 0 to indicate whether the minimum bounding rectangles of the two geometries g1 and g2
intersect.
MBRIntersects() and Intersects() are synonyms.
• MBROverlaps(g1, g2)
Two geometries spatially overlap if they intersect and their intersection results in a geometry of the same
dimension but not equal to either of the given geometries.
This function returns 1 or 0 to indicate whether the minimum bounding rectangles of the two geometries
g1 and g2 overlap.
MBROverlaps() and Overlaps() are synonyms.
• MBRTouches(g1, g2)
Two geometries spatially touch if their interiors do not intersect, but the boundary of one of the
geometries intersects either the boundary or the interior of the other.
This function returns 1 or 0 to indicate whether the minimum bounding rectangles of the two geometries
g1 and g2 touch.
• MBRWithin(g1, g2)
Returns 1 or 0 to indicate whether the minimum bounding rectangle of g1 is within the minimum
bounding rectangle of g2. This tests the opposite relationship as MBRContains().
mysql> SET @g1 = ST_GeomFromText('Polygon((0 0,0 3,3 3,3 0,0 0))');
mysql> SET @g2 = ST_GeomFromText('Polygon((0 0,0 5,5 5,5 0,0 0))');
mysql> SELECT MBRWithin(@g1,@g2), MBRWithin(@g2,@g1);
+--------------------+--------------------+
| MBRWithin(@g1,@g2) | MBRWithin(@g2,@g1) |
+--------------------+--------------------+
|                  1 |                  0 |
+--------------------+--------------------+
MBRWithin() and Within() are synonyms.
The OpenGIS specification defines the following functions that test the relationship between two geometry
values g1 and g2. The MySQL implementation uses minimum bounding rectangles, so these functions
return the same result as the corresponding MBR-based functions described earlier in this section. The
return values 1 and 0 indicate true and false, respectively.
