The [Tracking](http://api.npolar.no/tracking/?q=) API contains position and sensor data for various objects from the late 1980s until present. Data is stored in a JSON database holding one document per message sent from a transmitter platform. 

**Get one message per day?**
Use `group=measured-isodate`

**Get last known position?**
Use [group=platform&sort=measured+desc](http://api.nolar.no/tracking/?q=&group=platform&sort=measured+desc).

You can easily refine this by making sure the data contains positions (filter-latitude=-90..90), and by requesting just the fields you want:
[Last known position CSV](http://api.nolar.no/tracking/?q=&group=platform&fields=measured,latitude,longitude,object,individual,platform&filter-latitude=-90..90&format=csv)

### More information
* [Tracking Dataset](https://data.npolar.no/dataset/7e19e1eb-83ac-46b4-8b3a-befb860efe38)
* [[Tracking API JSON]] (data format)
* [[Tracking API FAQ]]
* [[Tracking Deployment API]]