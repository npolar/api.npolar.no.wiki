[http://api.npolar.no/tracking/deployment](http://api.npolar.no/tracking/deployment/?q=)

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

### Publish data
#### Polar bears
Create tagging seed: [polarbear_tagging-2013-09-13.csv](https://github.com/npolar/api.npolar.no/blob/2212d5262d99a97d890831939394a2925a97e1a2/seed/tracking/deployment/polarbear_tagging-2013-09-13.csv)
```sh
$ ./bin/npolar_csv_to_json seed/tracking/deployment/polarbear_tagging-2013-09-13.csv > seed/tracking/deployment/polarbear-deployment-2013-09-13.json
```

##### Initital POST
```sh
$ curl -niX POST https://api.npolar.no/tracking/deployment -H "Content-Type: application/json" -d@seed/tracking/deployment/polarbear-deployment-2013-09-13.json
```

##### Migration 0

See [tracking_deployment_migration0.rb](https://github.com/npolar/api.npolar.no/blob/ab0f3e788599c9167470486ee4189e75c2ec2ab4/migration/tracking_deployment_migration0.rb)

```sh
$ ./bin/npolar_api_migrator https://api.npolar.no/tracking/deployment TrackingDeploymentMigration0 --really > /dev/null
```