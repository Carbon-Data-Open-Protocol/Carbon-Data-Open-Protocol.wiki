# Why GIS files are required and useful in the context of carbon projects 
GIS files are invaluable in managing geographic properties of carbon projects. They allow for precise spatial representation of project areas, enabling effective monitoring, visualization, and analysis. These files facilitate communication between stakeholders, provide the foundation for reporting, and enhance the integration of carbon projects into geospatial systems. 

# GeoJSON as recommended format 
GeoJSON is recommended as the preferred format for capturing point, line, and area data related to carbon projects. Its lightweight, text-based structure and suitability for web mapping and real-time data exchange make it ideal for practical use in carbon project management. 

# Other notable file formats include: 
KML – Primarily used for displaying geographic data in 3D Earth browsers like Google Earth, including placing points, adding images, and visualizing data. An XML-based file that can contain various features like placemarks, images, polygons, 3D models, and textual descriptions. 

Shapefiles – Designed for storing and analyzing geographic features in GIS software. Consists of multiple files (.shp, .shx, .dbf, etc.) containing geometry, index, and attribute data, respectively. 

# GIS File Metadata 
Metadata is essential for GIS files to ensure clarity of the contents of those files as well as to increase interoperability. The metadata also captures the time period for which the information in GIS file is valid. 

It is recommended that GIS file records are linked to project types rather than directly to individual projects. This approach enhances differentiation of content composition and ensures better alignment with specific use cases. 

The metadata also captures the time period for which the information in GIS file is valid. 

Therefore, the GIS file Entity structure would look like:

[PICTURE HERE]

Proposed structure of the GIS File entity, capturing all metadata: 

field_name | cardinality (TBD) | datatype | required_optional
-- | -- | -- | --
File Name | 1..1 | string | required
File Format | 1..1? | ENUM | required
Validity Start Date | 1..1 | time stamp | required
Validity End Date | 0..1 | time stamp | optional
File Status | 1..1 | ENUM | required
File Created On | 1..1 | time stamp | required
File Edited On | 0..1 | time stamp | optional
File Deleted On | 0..1 | time stamp | optional
Area Type | 1..* | ENUM | optional
Geometry Type | 1..1 | ENUM | optional

File Status Enum values: 
* ACTIVE 
* ARCHIVED 
* ACQUIRED 
* CANCELLED 
* FAILED 
* PLANNED 
* POTENTIAL 
* REJECTED 

Geometry Type Enum: 
* Polygon 
* MultiPolygon 

Area Type Enum should resolve to an entity structured like below:

Area Type Name | Data Type
-- | --
Project Area | Vector
Reference Area | Vector
Leakage Area | Vector
Planting Area | Vector
Project Accounting Area | Vector
Donor Pool/Control Area | Vector
Administrative Boundaries | Vector
Deforested/Degraded Area | Vector
Fire Analysis Area | Vector
Land  Ownership Area | Vector
Buffer Area | Vector
Canon stocks | Raster
Land cover/biomes | Raster
Forest loss/gain/change | Raster
Canopy cover height | Raster
Biomass | Raster

> It should be noted that the above list is not final and exhaustive. It’s recommended that this is a separate entity (table) which can be updated as per requirements and feedback.

