Arctic fox GPS tracking data is available at https://api.npolar.no/tracking/arctic-fox/?q= [restricted]

For [metadata](https://data.npolar.no/dataset/e62ec1a4-9aac-4a2f-9973-76d772c87f94) of the dataset, visit [data.npolar.no](https://data.npolar.no).

See also [[Tracking API]], as the Arctic fox service is just a variant of the restricted Tracking API with the automatic query **object=Arctic fox**.

For internal data management documentation: [README](https://github.com/npolar/api.npolar.no/blob/master/external/cls.fr/arctic-fox/README.md).

## Data
### Query parameters

* Use **fields=** to set a comma-separated list of fields to retrieve, or just remove this parameter to get all fields.
* Use **format=** and **variant=** parameters to control the response format ("json", "csv") or variant.
* Use **limit=** to set the maximum number of documents to retrieve.

### Examples

#### Position data
**Individual 1**: JSON [array](http://api.npolar.no/tracking/arctic-fox/?q=&filter-individual=1&format=json&variant=array&fields=program,platform,individual,object,measured,latitude,longitude,lc,type,technology&limit=9999), JSON [feed](http://api.npolar.no/tracking/arctic-fox/?q=&filter-individual=1&format=json&variant=atom&fields=program,platform,individual,object,measured,latitude,longitude,lc,type,technology&limit=9999), [CSV](http://api.npolar.no/tracking/arctic-fox/?q=&filter-individual=1&format=csv&variant=atom&fields=program,platform,individual,object,measured,latitude,longitude,lc,type,technology&limit=9999)

**Platform 113909**: [CSV](http://api.npolar.no/tracking/arctic-fox/?q=&format=csv&fields=program,platform,individual,object,measured,latitude,longitude,lc,type,technology&filter-platform=113909&limit=9999)

### Sensor data

```json
{:message_type=>0, :battery_voltage=>3.536, :transmissions=>3200, :temperature=>13.0, :schedule=>"A"}
{:message_type=>2, :activity_today=>25, :activity_yesterday=>31, :activity_3_days_ago=>22}
{:message_type=>6, :battery_voltage=>3.444, :battery_current=>0.144, :reflection_coefficient=>34}
{:message_type=>7, :sensor_hour=>16, :sensor_minute=>46, :sensor_second=>58, :transmissions_total=>32768}
```

## Deployments
### Deployments of platform 113909
* [CSV](http://api.npolar.no/tracking/deployment/?q=&format=csv&fields=program,platform,individual,object,deployed,terminated,technology&filter-platform=113909&limit=9999)

### All Arctic fox trackers
* [CSV](http://api.npolar.no/tracking/deployment/?q=&format=csv&fields=program,platform,individual,object,deployed,terminated,technology&filter-object=Arctic fox&limit=9999)
* [JSON array](http://api.npolar.no/tracking/deployment/?q=&format=json&variant=array&fields=program,platform,individual,object,deployed,terminated,technology&filter-object=Arctic fox&limit=9999) 