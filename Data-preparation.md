## Preparing scientific data prior to publishing in a Npolar API

### Elevator-pitch version
* Create UTF-8 text files
* Format data as CSV or JSON
* Consult the destination API's schema for variable names 
* Bundle properties measured at the same space/time into documents (equivalent to one row of CSV)

### About the Npolar API
The [Npolar API](https://api.npolar.no) is searchable web data store open for any kind of data originating from Norwegian Polar Institute's activities.

When data is published in a Npolar API, it is machine readable in multiple formats by any client with web access.

The Npolar API is developed by [Norwegian Polar Data Centre](https://data.npolar.no) (NPDC) staff on top of the powerful [Lucene]() search engine and [JSON]() database [CouchDB]().

### Data documents
Before publishing data you need to break it down to a simple 2-dimensional (tabular) structure where each document (or line) contains:
* latitude
* longitude
* time ("measured")
* one or more properties (preferably scalar values, but vectors or arrays of objects are also possible)

Example of the above mould expressed in three formats

**CSV** (tab separated):
```CSV
latitude	longitude	measured	sea_water_salinity	sea_water_temperature	sea_water_pressure_due_to_sea_water	cruise	station
77.5	3.0	2000-09-04T16:45:10Z	35.0057	3.0158	65.0	Framstrait-2000	59
```

**JSON** (array)
```JSON
[{ "sea_water_temperature": 3.0158,
  "station": "59",
  "sea_water_pressure_due_to_sea_water": 65,
  "measured": "2000-09-04T16:45:10Z",
  "longitude": 3,
  "latitude": 77.5,
  "sea_water_salinity": 35.0057,
  "cruise": "Framstrait-2000"
}]
```

* [GeoJSON](http://api.npolar.no/oceanography/?q=&filter-collection=cast&filter-station=59&filter-cruise=Framstrait-2000&format=geojson&fields=sea_water_salinity,cruise,sea_water_temperature,sea_water_pressure_due_to_sea_water,latitude,longitude,station,collection,measured&limit=1)
* [JSON](http://api.npolar.no/oceanography/?q=&filter-collection=cast&filter-station=59&filter-cruise=Framstrait-2000&format=json&fields=sea_water_salinity,cruise,sea_water_temperature,sea_water_pressure_due_to_sea_water,latitude,longitude,station,collection,measured&limit=1&variant=array) array

All of the above documents are compatible with the variable defined in the [Oceanography API's JSON schema](https://github.com/npolar/api.npolar.no/blob/master/schema/oceanography_point-1.0.0.json).

By breaking down the data into space-time points of measurements, the same data model applies no matter if the position is fixed or shifting, or it the measured time is fixed or varies (in contrast to e.g. [NOAA's approach](http://www.nodc.noaa.gov/data/formats/netcdf/v2.0/#keyprinciples).

Here's [CSV of the entire CTD profile of station 59 in the Framstrait-2000 cruise](http://api.npolar.no/oceanography/?q=&filter-station=59&filter-cruise=Framstrait-2000&format=csv&fields=latitude,longitude,measured,sea_water_salinity,sea_water_temperature,sea_water_pressure_due_to_sea_water,cruise,station&limit=all&sort=sea_water_pressure_due_to_sea_water) 

Use any 

### Normative references
* Date/time: http://tools.ietf.org/html/rfc3339
* GeoJSON: https://tools.ietf.org/html/draft-ietf-geojson-01