Bird-borne [North Star](https://www.northstarst.com) Argos transmitters use a 4-byte sensor data format.

### Temperature
Temperature data is in the 3rd byte, when the first byte is "02".

Decimal values of 127 or less are positive (+) temperatures in Celsius, but values >= 128 are negative numbers and needs special attention/conversion, see below.

Blake Henke, North Star:
>On a living bird, the bird’s body heat tends to keep the PTT temperature about 10-15 degrees C above ambient.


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
The same data as [JSON Array](http://api.npolar.no/tracking/?q=&fields=measured,type,platform,latitude,longitude,individual,sensor_data&filter-sensor_data=02&limit=1000&format=json&variant=array&filter-platform=83287&sort=measured+desc&filter-technology=argos)

## Documentation

[**MESSAGE FORMATS FOR THE FOUR-BYTE SENSOR DATA BROADCAST BY North Star PTT TRANSMITTERS**](https://raw.githubusercontent.com/npolar/argos-ruby/master/documents/northstarst.com/message-formats-4-byte-sensor-data.txt)

>(5) Temperature - The temperature is in degrees centegrade. Negative temperatures are given in two's complement representation.  The temperature is a single byte signed (two's complement) integer.

>	(5) Temperature (Centigrade)
>		This is the signed integer value of the received data in whole degrees.  Signed integers use the most significant bit to indicate whether the number is positive (in binary notation bit 7 = 0) or negative (bit 7 = 1).
Positive numbers are converted directly to integers.  Negative numbers require that a two's complement conversion of the received data be performed to get the signed integer result. In order to perform a two's complement conversion,
first complement the number and then add a one to the result, remembering to append the negative sign to the number.  For example, signed integer ECH is converted to a "signed" number as follows,
>
>			     	ECH = 1110 1100   (binary)
>	      Complement of ECH = 0001 0011
>	Two's complement of ECH = (-) (0001 0011) + (0000 0001)
>						= (-) (0001 0100)    (binary)
>						= (-) 14H		(hexadecimal)
>						= (-) 20 		(decimal)
>
>On the other hand, if the temperature data is 14H then since the sign bit (bit 7) is positive the temperature is positive,
>
>	Temperature = 14H = 0001 0100 (binary) = 20 (decimal) 
>	Temperature = (+) 20  centigrade.
