Data service: http://api.npolar.no/tracking/svalbard-reindeer/?q= [**restricted**]

## Data access
GPS positions are kept in the fields latitude,longitude and may be exported as JSON (Tracking JSON, GeoJSON), and CSV.

## Deployments

### All Svalbard reindeer trackers
* [CSV](http://api.npolar.no/tracking/deployment/?q=&format=csv&fields=provider,technology,platform,individual,platform_name,object,deployed,registered,features.properties.measured&filter-object=Svalbard+reindeer&limit=999&sort=-features.properties.measured)
* [JSON array](http://api.npolar.no/tracking/deployment/?q=&format=json&variant=array&fields=provider,technology,platform,individual,platform_name,object,deployed,registered,features.properties.measured&filter-object=Svalbard+reindeer&limit=999&sort=-features.properties.measured) 

## More information

Metadata for this dataset is published on [data.npolar.no](https://data.npolar.no/dataset/e62ec1a4-9aac-4a2f-9973-76d772c87f94).

See also [[Tracking API]] - the Svalbard reindeer tracking API is just a variant of the Tracking API with the automatic query **object=Svalbard reindeer**.
