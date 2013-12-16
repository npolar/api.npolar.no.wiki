Production: [http://api.npolar.no/tracking](http://api.npolar.no/tracking/?q=)

The /tracking API contains position and sensor data collected by the Norwegian Polar Institute since 1989.

Important: Before publishing data into /tracking, make sure to update that the [Tracking Deployment API] with tagging metadata (linking tracking platform ids with species and individual). Also, make sure to publish the source data into /source.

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