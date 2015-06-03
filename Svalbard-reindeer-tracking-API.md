Data service: http://api.npolar.no/tracking/svalbard-reindeer/?q= [**restricted access**]

## Data access
GPS positions are kept in the fields latitude,longitude and may be exported as JSON, GeoJSON, and CSV.

* [CSV](http://api.npolar.no/tracking/svalbard-reindeer/?q=&format=csv&fields=measured,platform,provider,latitude,longitude,altitude,activity_y,activity_x,hdop,temperature,time_to_fix,satellites,comment)
* [JSON](http://api.npolar.no/tracking/svalbard-reindeer/?q=&format=json&variant=array&fields=measured,platform,provider,latitude,longitude,altitude,activity_y,activity_x,hdop,temperature,time_to_fix,satellites,comment)
* [GeoJSON](http://api.npolar.no/tracking/svalbard-reindeer/?q=&format=geojson&fields=measured,platform,provider,latitude,longitude,altitude,activity_y,activity_x,hdop,temperature,time_to_fix,satellites,comment)

## Deployments
### All Svalbard reindeer trackers
Deployment metadata, including deployed time and individual:

* [CSV](http://api.npolar.no/tracking/deployment/?q=&format=csv&fields=provider,technology,platform,individual,platform_name,object,deployed,registered,features.properties.measured&filter-object=Svalbard+reindeer&limit=999&sort=-features.properties.measured)
* [JSON](http://api.npolar.no/tracking/deployment/?q=&format=json&variant=array&fields=provider,technology,platform,individual,platform_name,object,deployed,registered,features&filter-object=Svalbard+reindeer&limit=999&sort=-features.properties.measured)

## More information

Metadata for this dataset is published on [data.npolar.no](https://data.npolar.no/dataset/e62ec1a4-9aac-4a2f-9973-76d772c87f94).

See also [[Tracking API]] - the Svalbard reindeer tracking API is just a variant of the Tracking API with the automatic query **object=Svalbard reindeer**.
