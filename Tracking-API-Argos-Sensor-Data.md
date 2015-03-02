### [North Star](https://www.northstarst.com)

#### 4-byte sensor data
Documentation: "MESSAGE FORMATS FOR THE FOUR-BYTE SENSOR DATA BROADCAST BY North Star PTT TRANSMITTERS"

**Temperature**
Temperature in Celsius is the 3rd byte, when the first byte is "02"

>(5) Temperature - The temperature is in degrees centegrade. Negative temperatures are given in two's >complement representation.  The temperature is a single byte signed (two's complement) integer.

* [Platform 83287](http://api.npolar.no/tracking/?filter-type=ds&q=&fields=measured,platform,latitude,longitude,individual,sensor_data&filter-sensor_data=02&limit=1000&format=csv&filter-platform=83287&sort=measured+desc)
```
measured	platform	latitude	longitude	individual	sensor_data
2009-09-06T12:51:07Z	83287			10	02|166|24|188
2009-09-06T12:47:07Z	83287			10	02|166|24|188
2009-09-06T12:39:07Z	83287	78.273	15.872	10	02|166|24|188
```
