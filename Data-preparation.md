# Preparing data prior to publishing

## Elevator-pitch version
* Create UTF-8 text files
* Format data as CSV or JSON
* Consult the destination API's schema for variable names 
* Bundle properties measured at the same space/time into documents (equivalent to one row of CSV)

## About the Npolar API
The [Npolar API](https://api.npolar.no) is searchable web data store open for any kind of data originating from Norwegian Polar Institute's activities.

When data is published in a Npolar API, it is machine readable in multiple formats by any client with web access.

The Npolar API is developed by [Norwegian Polar Data Centre](https://data.npolar.no) (NPDC) staff on top of the powerful [Lucene]() search engine and [JSON]() database [CouchDB]().

## Data documents
Before publishing data you need to break it down to a simple 2-dimensional (tabular) structure where each document (or line) contains:
* latitude
* longitude
* time ("measured")
* one or more properties (scalar values is preferred)

Example of the above mould expressed in three formats

**CSV** (tab separated):
```CSV
latitude	longitude	measured	sea_water_salinity	sea_water_temperature	sea_water_pressure_due_to_sea_water	cruise	station
77.5	3.0	2000-09-04T16:45:10Z	35.0057	3.0158	65.0	Framstrait-2000	59
```
See also: [CSV of the entire CTD profile of station 59 in the Framstrait-2000 cruise](http://api.npolar.no/oceanography/?q=&filter-collection=cast&filter-station=59&filter-cruise=Framstrait-2000&format=csv&fields=latitude,longitude,measured,sea_water_salinity,sea_water_temperature,sea_water_pressure_due_to_sea_water,cruise,station&limit=all&sort=sea_water_pressure_due_to_sea_water) 

* [GeoJSON](http://api.npolar.no/oceanography/?q=&filter-collection=cast&filter-station=59&filter-cruise=Framstrait-2000&format=geojson&fields=sea_water_salinity,cruise,sea_water_temperature,sea_water_pressure_due_to_sea_water,latitude,longitude,station,collection,measured&limit=1)
* [JSON](http://api.npolar.no/oceanography/?q=&filter-collection=cast&filter-station=59&filter-cruise=Framstrait-2000&format=json&fields=sea_water_salinity,cruise,sea_water_temperature,sea_water_pressure_due_to_sea_water,latitude,longitude,station,collection,measured&limit=1&variant=array) array