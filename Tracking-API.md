[http://api.npolar.no/tracking](http://api.npolar.no/tracking/?q=)

The /tracking API contains position and sensor data collected by the Norwegian Polar Institute since 1989.

Publishing tracking data consists of 3 steps:
1. Analyse and publish source metadata and raw source documents to /source
2. Update the **deployment** metadata (linking species and individuals to tracking platform id)
3. Publish the actual tracking data

## Argos data
```json
$ argos-ruby --action=source --level=debug /mnt/datasets/Tracking/ARGOS/archive/2007/2007-01 
D, [2013-12-16T21:20:31.819633 #5704] DEBUG -- : /home/ch/github.com/argos-ruby/bin/argos-ruby {:format=>"json", :action=>"source", :level=>0, :dest=>nil, :filter=>nil}
D, [2013-12-16T21:20:31.820167 #5704] DEBUG -- : ********************************************************************************
D, [2013-12-16T21:20:31.832951 #5704] DEBUG -- : Parsing ARGOS DS file /mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/CD-ROM_2362_1_01_2_DB_DS.txt source:bb1e02a80430531b1eed6536d04e3ba9707d603c (6101291 bytes)
D, [2013-12-16T21:20:35.170505 #5704] DEBUG -- : Parsed 4316 Argos DS messages into Argos::Ds Array
D, [2013-12-16T21:20:35.173066 #5704] DEBUG -- : 4316 / 4316 messages contained measurements
I, [2013-12-16T21:20:36.689265 #5704]  INFO -- : Unfolded 4316 ARGOS DS position and sensor messages into 9373 new documents source:bb1e02a80430531b1eed6536d04e3ba9707d603c /mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/CD-ROM_2362_1_01_2_DB_DS.txt
D, [2013-12-16T21:20:37.121951 #5704] DEBUG -- : ********************************************************************************
D, [2013-12-16T21:20:37.139264 #5704] DEBUG -- : Parsing Argos DIAG file /mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/CD-ROM_2362_1_01_1_DB_DIAG.txt sha1:16842c1c1b906e394ace99babae0d07c0047996b (3124600 bytes)
I, [2013-12-16T21:20:41.172986 #5704]  INFO -- : Parsed 4316 Argos DIAG segments sha1:16842c1c1b906e394ace99babae0d07c0047996b /mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/CD-ROM_2362_1_01_1_DB_DIAG.txt
I, [2013-12-16T21:20:41.369194 #5704]  INFO -- : Unique DIAG messages: 4313 sha1: 16842c1c1b906e394ace99babae0d07c0047996b /mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/CD-ROM_2362_1_01_1_DB_DIAG.txt
I, [2013-12-16T21:20:41.465313 #5704]  INFO -- : Documents (Σcount): 13686, sources: 2 (ds: 1, diag: 1), bundle: f63f859ecb1340e84d71cf5522faf25453d64334, glob: /mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/**/*
[{"id":"bb1e02a80430531b1eed6536d04e3ba9707d603c","technology":"argos","collection":"tracking","type":"ds","programs":[9660],"platforms":[2165,2166,2167,2170,2174,2178,2182,2183,2186,2188,8569,8572,8573,9694,9696,10621,10783],"start":"2007-01-01T00:10:09Z","stop":"2007-01-31T23:56:40Z","north":83.856,"east":48.934,"south":57.908,"west":-134.513,"latitude_mean":79.197,"longitude_mean":15.795,"filename":"/mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/CD-ROM_2362_1_01_2_DB_DS.txt","filesize":6101291,"messages":4316,"filter":null,"size":9373,"glob":"/mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/**/*","bundle":"f63f859ecb1340e84d71cf5522faf25453d64334","total":13686},{"id":"16842c1c1b906e394ace99babae0d07c0047996b","technology":"argos","collection":"tracking","type":"diag","programs":[],"platforms":[2165,2166,2167,2170,2174,2178,2182,2183,2186,2188,8569,8572,8573,9694,9696,10621,10783],"start":"2006-11-01T02:29:37Z","stop":"2007-01-31T23:56:40Z","north":83.856,"east":141.397,"south":0.0,"west":-134.513,"latitude_mean":78.812,"longitude_mean":17.254,"filename":"/mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/CD-ROM_2362_1_01_1_DB_DIAG.txt","filesize":3124600,"messages":4313,"filter":null,"size":4313,"multiplicates":["65af8b2c41bda9af94f4100076ab187a2c3ae62a","6fafd51165c50102dc44ec54e0cc8d0171aa0e36","0f59fd67ffad20ecfaa4298f265ba1206c110887"],"glob":"/mnt/datasets/Tracking/ARGOS/archive/2007/2007-01/**/*","bundle":"f63f859ecb1340e84d71cf5522faf25453d64334","total":13686}]

```

***

* [Metadata on data.npolar.no](https://data.npolar.no/dataset/7e19e1eb-83ac-46b4-8b3a-befb860efe38)
* [http://api.npolar.no/tracking](http://api.npolar.no/tracking/?q=)
* [[Tracking API Publish Data]]

Queries
* [First](http://api.npolar.no/tracking/?q=&start=0&limit=25&sort=positioned+asc&filter-valid=true&filter-platform=74772&limit=1&format=csv&fields=positioned,latitude,longitude,technology,program,platform,object,individual) / [last](http://api.npolar.no/tracking/?q=&start=0&limit=25&sort=positioned+desc&filter-valid=true&filter-platform=74772&limit=1&format=csv&fields=positioned,latitude,longitude,technology,program,platform,object,individual) position (for platform [74772](http://api.npolar.no/tracking/deployment/?q=&filter-platform=74772)) -- as CSV

### Create database

```sh
$ curl -knXPUT https://dbmaster.data.npolar.no:6984/tracking
```
### Create search index (Solr core)
Enter Solr home and duplicate an existing core, and then symlink to the tracking schema.xml
```sh
# cd /srv/dbmaster.data.npolar.no/solr/home
# rsync -avP collection1/ tracking
# cd /srv/dbmaster.data.npolar.no/solr/home/tracking/conf
# rm -f schema.xml && ln -s /srv/api.npolar.no/search/solr/tracking/schema.xml 
# service tomcat7 restart
```

### Create service
```sh
$ curl -nXPUT https://api.npolar.no/service/tracking-api -H "Content-Type: application/json" -d@seed/service/tracking-api.json
# service api restart
```
Service seed: [tracking-api.json](https://github.com/npolar/api.npolar.no/blob/master/seed/service/tracking-api.json )

### Publish data
```sh
# First - the source bundle
argos-ruby source /mnt/datasets/Tracking/ARGOS/ArgosData/2013/2013-01 | curl -kniX POST http://api.npolar.no/source?overwrite=true -d@- -H "Content-Type: application/json"
# Second the actual data
argos-ruby /mnt/datasets/Tracking/ARGOS/ArgosData/2013/2013-01 | npolar_api -d@- http://api.npolar.no/tracking

```
* http://api.npolar.no/source/?q=&filter-bundle=94dbce910a168a6706e7399b01750dd2e4681a66
* http://api.npolar.no/tracking/?q=&filter-source=104ff21be2ff8a95f53a7ccae38075f2385f64df
* http://api.npolar.no/tracking/?q=&filter-source=48b479f842e84838367ced28162b173463e4650e