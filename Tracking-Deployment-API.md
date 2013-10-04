[/tracking/deployment](http://api.npolar.no/tracking/deployment)
### Create service
```sh
curl -knXPUT couchdb:5984/tracking_deployment
curl -knXPUT http://api:9393/service/tracking-deployment-api -H "Content-Type: application/json" -d@seed/service/tracking-deployment-api.json
```
Service seed: [tracking-deployment-api.json ](https://github.com/npolar/api.npolar.no/blob/master/seed/service/tracking-deployment-api.json )

#### Polar bears
Create tagging seed: [polarbear_tagging-2013-09-13.csv](https://github.com/npolar/api.npolar.no/blob/2212d5262d99a97d890831939394a2925a97e1a2/seed/tracking/deployment/polarbear_tagging-2013-09-13.csv)
```sh
$ ./bin/npolar_csv_to_json seed/tracking/deployment/polarbear_tagging-2013-09-13.csv > seed/tracking/deployment/polarbear-deployment-2013-09-13.json
```

#### Initital POST
```sh
curl -iknXPOST http://api:9393/tracking/deployment?overwrite=true -H "Content-Type: application/json" -d@seed/tracking/deployment/polarbear-deployment-2013-09-13.json
```
Migration 0
```sh
./bin/npolar_api_migrator http://api:9393/tracking/deployment TrackingDeploymentMigration0 --really > /dev/null
```