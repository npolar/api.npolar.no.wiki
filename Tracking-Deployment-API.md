The [Tracking Deployment API](http://api.npolar.no/tracking/deployment/?q=) contains metadata about tracking device deployments:
* When was a device `deployed` and `terminated`?
* What kind of `object` is it? Which `species`? Which `individual`?
* What tracking `technology` was used?
* What is the `platform` (device identifier)?

## Data

### [Ivory gulls](http://api.npolar.no/editlog/c26f683c-e21f-42a1-b749-977315176a5c)

```shus
~/github.com/api.npolar.no/seed/tracking/deployment$ cat argos-program-10660.tsv | npolar_csv_to_json | npolar_api https://api.npolar.no/tracking/deployment -d@-
```

### Svalbard rock ptarmigans
cat argos-program-14660.tsv | npolar_csv_to_json | npolar-api /tracking/deployment -d@-

### Arctic foxes
....

### Polar bears
Create tagging seed: [polarbear_tagging-2013-09-13.tsv](https://github.com/npolar/api.npolar.no/blob/master/seed/tracking/deployment/polarbear_tagging-2013-09-13.tsv)
```sh
$ ./bin/npolar_csv_to_json seed/tracking/deployment/polarbear_tagging-2013-09-13.tsv > seed/tracking/deployment/polarbear-deployment-2013-09-13.json
```

#### Initital POST
```sh
$ curl -niX POST https://api.npolar.no/tracking/deployment -H "Content-Type: application/json" -d@seed/tracking/deployment/polarbear-deployment-2013-09-13.json
```

#### Migration 0-1
See [tracking_deployment_migration0.rb](https://github.com/npolar/api.npolar.no/blob/ab0f3e788599c9167470486ee4189e75c2ec2ab4/migration/tracking_deployment_migration0.rb)

```sh
$ ./bin/npolar_api_migrator https://api.npolar.no/tracking/deployment TrackingDeploymentMigration0 --really > /dev/null
$ ./bin/npolar_api_migrator https://api.npolar.no/tracking/deployment TrackingDeploymentMigration1 --really > /dev/null
```

## Deploy
### Create database

```sh
$ curl -nXPUT couchdb:5984/tracking-deployment
```
### Create search index

```sh
$ curl -XPUT localhost:9200/tracking
$ curl -XPUT localhost:9200/tracking/tracking-deployment/_mapping -d@search/elasticsearch/mapping/tracking-deployment.json
```
Mapping: https://github.com/npolar/api.npolar.no/blob/

### Create service
```sh
$ curl -nXPUT https://api.npolar.no/service/tracking-deployment-api -H "Content-Type: application/json" -d@seed/service/tracking-deployment-api.json
```
Service seed: [tracking-deployment-api.json ](https://github.com/npolar/api.npolar.no/blob/master/seed/service/tracking-deployment-api.json )