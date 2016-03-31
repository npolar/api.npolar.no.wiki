## Preparing scientific data prior to publishing

The following is a guide for scientists and others planning to deliver data to [Norwegian Polar Data Centre](https://data.npolar.no) (NPDC) staff for publishing on the web, in the [Npolar API](https://api.npolar.no)  system.

### Elevator-pitch version
* Create UTF-8 text files
* Format data as CSV or JSON
* Consult the destination API's schema for variable names and format rules
* Bundle properties measured at the same space/time into documents (equivalent to one row of CSV)

### About the Npolar API
The Npolar API system consists of searchable web data stores open for any kind of data originating from the Norwegian Polar Institute's activities.

When data is published in a Npolar API, it is machine readable in multiple formats by any client with web access.

The Npolar API is developed by NPDC staff on top of the powerful [Lucene](https://lucene.apache.org/core/) search engine and [JSON](http://www.json.org/) database [CouchDB](http://couchdb.apache.org/).

### Data atoms
Before publishing data you need to break it down to a simple 2-dimensional (tabular) structure where each data atom (equivalent to one row of CSV) contains:
* latitude
* longitude
* time ("measured")
* one or more properties (preferably scalar values, but vectors or arrays of objects are also possible)

### Example (oceanography profile)
Example of the above mould expressed in three formats for a oceanography profile:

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

And lastly: [GeoJSON](http://api.npolar.no/oceanography/?q=&filter-collection=cast&filter-station=59&filter-cruise=Framstrait-2000&format=geojson&fields=sea_water_salinity,cruise,sea_water_temperature,sea_water_pressure_due_to_sea_water,latitude,longitude,station,collection,measured&limit=1) (straight from the Oceanography API).

All of the above documents are compatible with the variable defined in the [Oceanography API's JSON schema](https://github.com/npolar/api.npolar.no/blob/master/schema/oceanography_point-1.0.0.json).

Use any of the above data formats for points, and GeoJSON for other geometries.

### Retrieving data
By breaking down the data into space-time points of measurements, the same data model applies no matter if the position is fixed or shifting, or it the measured time is fixed or varies (in contrast to e.g. [NOAA's approach](http://www.nodc.noaa.gov/data/formats/netcdf/v2.0/#keyprinciples).

Retrieving data that belongs together is simple, here's the [CSV of the entire CTD profile of station 59 in the Framstrait-2000 cruise](http://api.npolar.no/oceanography/?q=&filter-station=59&filter-cruise=Framstrait-2000&format=csv&fields=latitude,longitude,measured,sea_water_salinity,sea_water_temperature,sea_water_pressure_due_to_sea_water,cruise,station&limit=all&sort=sea_water_pressure_due_to_sea_water)

### Permanant URIs 

Notice the `filter-property=value` in the web address above, these makes it easy to link to any combination of data for any property. The permanent address of the entire Framstrait-2000 dataset is then, simply:

http://api.npolar.no/oceanography/?q=&filter-cruise=Framstrait-2000

### Download data

**curl**
```sh
curl -H "Accept-Encoding: gzip" "http://api.npolar.no/oceanography/?q=&filter-cruise=Framstrait-2000&limit=all&format=csv" > fs2000-oceanography.csv
```

### Normative references
* Date/time: http://tools.ietf.org/html/rfc3339
* JSON: https://tools.ietf.org/html/rfc7159
* GeoJSON: https://tools.ietf.org/html/draft-ietf-geojson-01