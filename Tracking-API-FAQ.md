**Get one message per day?**
Use `group=measured-isodate`

**Get last known position?**
Use [group=platform&sort=measured+desc](http://api.nolar.no/tracking/?q=&group=platform&sort=measured+desc).

You can easily refine this by making sure the data contains positions (filter-latitude=-90..90), and by requesting just the fields you want:
[Last known position CSV](http://api.nolar.no/tracking/?q=&group=platform&fields=measured,latitude,longitude,object,individual,platform&filter-latitude=-90..90&format=csv)


## Transmitters
**What is being tracked?**
The movements of polar animals and other objects like buoys and expedition vessels.
For details on each individual transmitter, see the Tracking Deployment API
Q. How do I retrieve a complete list of transmitters, including when it was started?

A. Use the [[Tracking Deployment API]], for example [Polar bear deployments CSV](http://api.npolar.no/tracking/deployment/?q=&filter-object=Polar+bear&format=csv&fields=platform,technology,individual,deployed,terminated&sort=platform,deployed&limit=9999)

## Argos

## Argos data formats

Argos data is originally plain text files, known as DS and DIAG files (formerly .DAT and .DIA).

The Argos data is stored consists of JSON 
http://json.org/
https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa

Q. Is all the original data preserved in the Tracking API?
A. Yes. All data is converted to JSON, see argos-ruby for details on the data format, or this example


Q. Can I access the data giving information on the error ellipse for each position (radius, semi-minor and semi-major axes)? I use them in my location filtering. I did not manage to retrieve them.
lc
location class
http://www.argos-system.org/web/en/78-faq.php
http://www.argos-system.com/html/system/kalman_faq_en.html
http://www.telonics.com/technotes/argosintro.php
Accuracy of ARGOS Locations of Pinnipeds at-Sea Estimated Using Fastloc GPS http://www.plosone.org/article/info:doi/10.1371/journal.pone.0008677
https://www.movebank.org/node/38

Q. Do you have all the technical information on the collars used
Q. the first sensor data column should provide with information from a temperature logger. 

"deploymenT" => 

http://api.npolar.no/tracking/deployment/a670226c-8a78-42a2-9309-9ab987780ea6


**Q. Why do sensor data sometimes contain more values?**

A. In the original Argos data, the number of sensor data varies, more than it should, ie. sometimes a large number og sensor data is present, while only (e.g.) 3 is expected.
Notice that the "warn" field contains "sensors-count-mismatch" if the reported (in the Argos message) number of "sensors" is different from the actual sensor count (the number of itmes in "sensor_data")

**Q. Is it possible to remove data with wrong sensor count?**

A. Yes, supplying a query like
http://api.npolar.no/tracking/?filter-sensors=3&filter--warn=sensors-count-mismatch&q=&format=



**Why are some individuals missing?**

A. The Tracking API consists of the original Argos data (where only the "platform" (PTT) is present),
combined with tagging data from the Norwegian Polar Institue, found in the Tracking Deployment API,
where "species", tagging date ("deployed") and "individual" is found.

Normally "individual" contains an indvidual ID, but in some cases it's not possible to identify individuals uniquely,
then "individuals" contains an array of possible matches, and "deployments" an array of possible deployment URIs.