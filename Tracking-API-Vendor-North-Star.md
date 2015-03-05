Bird-borne [North Star](https://www.northstarst.com) Argos transmitters use a 4-byte sensor data format, see [**MESSAGE FORMATS FOR THE FOUR-BYTE SENSOR DATA BROADCAST BY North Star PTT TRANSMITTERS**](https://raw.githubusercontent.com/npolar/argos-ruby/master/documents/northstarst.com/message-formats-4-byte-sensor-data.txt) for detailed documentation.

The [argos-ruby](https://github.com/npolar/argos-ruby) project contains a [decoder](https://github.com/npolar/argos-ruby/blob/master/lib/argos/northstar_4bytes.rb).

### Temperature
Temperature data is in the 3rd byte, when the first byte is "02".

Blake Henke, North Star:
>On a living bird, the bird’s body heat tends to keep the PTT temperature about 10-15 degrees C above ambient.

* Numbers <= 127 are positive temperatures (in Celsius)
* Numbers >= 128 are negative numbers, they need a conversion

Negative numbers conversion: complement (flip) the 8-bit byte string, add 1, and set to negative

Example query [Temperature data of Argos platform 83287](http://api.npolar.no/tracking/?q=&fields=measured,type,platform,latitude,longitude,individual,sensor_data&filter-sensor_data=02&limit=1000&format=csv&filter-platform=83287&sort=measured+desc&filter-technology=argos) (CSV)
```
measured	platform	latitude	longitude	individual	sensor_data
2009-04-06T22:07:11Z	ds	83287	35.771	-78.849	10	02|174|20|184
2009-04-06T17:32:24Z	ds	83287			10	02|179|54|135
2009-04-06T17:28:24Z	ds	83287			10	02|179|54|135
2009-04-06T17:04:23Z	ds	83287			10	02|178|48|128
2009-04-06T17:04:23Z	diag	83287			10	02|178|48|128
2009-04-06T16:40:21Z	ds	83287	35.758	-78.816	10	02|178|48|128
2009-04-06T16:39:51Z	diag	83287	35.758	-78.816	10	02|178|48|128
2009-04-06T15:20:18Z	ds	83287			10	02|175|21|184
2009-04-06T15:20:17Z	diag	83287	36.999	-85.3	10	02|175|21|184
2008-05-03T15:15:32Z	ds	83287	78.237	15.511		02|168|01|171
```
Notice how the temperature rises after the tag is deployed, read from the bottom. (The first row has no "individual", this is before the tag is deployed, temperature is 1 C).

The same data as [JSON Array](http://api.npolar.no/tracking/?q=&fields=measured,type,platform,latitude,longitude,individual,sensor_data&filter-sensor_data=02&limit=1000&format=json&variant=array&filter-platform=83287&sort=measured+desc&filter-technology=argos)