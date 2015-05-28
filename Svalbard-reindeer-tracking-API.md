Data service: http://api.npolar.no/tracking/svalbard-reindeer/?q= [**restricted access**]

## Data access
GPS positions are kept in the fields latitude,longitude and may be exported as JSON (Tracking JSON, GeoJSON), and CSV.

**Individual 1**: 
* Tracking JSON [array](http://api.npolar.no/tracking/svalbard-reindeer/?q=&filter-individual=1&format=json&variant=array&fields=program,platform,individual,object,measured,latitude,longitude,lc,type,technology&limit=9999)
* Tracking JSON [feed]
* GeoJSON [LineString]
* GeoJSON [Point]s
* [CSV]()

## Deployments

### All Svalbard reindeer trackers
* [CSV](http://api.npolar.no/tracking/deployment/?q=&format=csv&fields=provider,technology,platform,individual,platform_name,object,deployed,registered,features.properties.measured&filter-object=Svalbard+reindeer&limit=999&sort=-features.properties.measured)
* [JSON array](http://api.npolar.no/tracking/deployment/?q=&format=json&variant=array&fields=provider,technology,platform,individual,platform_name,object,deployed,registered,features&filter-object=Svalbard+reindeer&limit=999&sort=-features.properties.measured) 

## More information

Metadata for this dataset is published on [data.npolar.no](https://data.npolar.no/dataset/e62ec1a4-9aac-4a2f-9973-76d772c87f94).

See also [[Tracking API]] - the Svalbard reindeer tracking API is just a variant of the Tracking API with the automatic query **object=Svalbard reindeer**.
