Production: [http://api.npolar.no/tracking](http://api.npolar.no/tracking/?q=)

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
argos parse /mnt/datasets/Tracking/ARGOS/ArgosData/2013/2013-01 | npolar_api -d@- http://api.npolar.no/tracking
```