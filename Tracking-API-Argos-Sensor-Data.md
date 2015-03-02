### [North Star](https://www.northstarst.com)

#### 4-byte sensor data
Documentation: "MESSAGE FORMATS FOR THE FOUR-BYTE SENSOR DATA BROADCAST BY North Star PTT TRANSMITTERS"

**Temperature**
Temperature in Celsius is the 3rd byte, when the first byte is "02"

>(5) Temperature - The temperature is in degrees centegrade. Negative temperatures are given in two's >complement representation.  The temperature is a single byte signed (two's complement) integer.

>	(5) Temperature (Centigrade)
>		This is the signed integer value of the received data in whole degrees.  Signed integers >use the most significant bit to indicate whether the number is positive (in binary notation bit 7 = 0) >or negative (bit 7 = 1).
>Positive numbers are converted directly to integers.  Negative numbers require that a two's complement >conversion of the received data be performed to get the signed integer result. In order to perform a >two's complement conversion,
>first complement the number and then add a one to the result, remembering to append the negative sign to >the number.  For example, signed integer ECH is converted to a "signed" number as follows,
>
>			     	ECH = 1110 1100   (binary)
>	      Complement of ECH = 0001 0011
>	Two's complement of ECH = (-) (0001 0011) + (0000 0001)
>						= (-) (0001 0100)    (binary)
>						= (-) 14H		(hexadecimal)
>						= (-) 20 		(decimal)
>
>On the other hand, if the temperature data is 14H then since the sign bit (bit 7) is positive the >temperature is positive,
>
>	Temperature = 14H = 0001 0100 (binary) = 20 (decimal) 
>	Temperature = (+) 20  centigrade.

* [Platform 83287](http://api.npolar.no/tracking/?filter-type=ds&q=&fields=measured,platform,latitude,longitude,individual,sensor_data&filter-sensor_data=02&limit=1000&format=csv&filter-platform=83287&sort=measured+desc)
```
measured	platform	latitude	longitude	individual	sensor_data
2009-09-06T12:51:07Z	83287			10	02|166|24|188
2009-09-06T12:47:07Z	83287			10	02|166|24|188
2009-09-06T12:39:07Z	83287	78.273	15.872	10	02|166|24|188
```
