[/tracking/deployment](http://api.npolar.no/tracking/deployment)
### Create service
```sh
curl -knXPUT couchdb:5984/tracking_deployment
curl -knXPUT http://api:9393/service/tracking-deployment-api -H "Content-Type: application/json" -d@seed/service/tracking-deployment-api.json
```
Service seed: [tracking-deployment-api.json ](https://github.com/npolar/api.npolar.no/blob/master/seed/service/tracking-deployment-api.json )

#### Polar bears
Create tagging seed
```sh
$ ./bin/npolar_csv_to_json seed/tracking/polarbear_tagging-2013-09-13.csv -  '{"object":"Polar bear", "id": "$uuid", "species": "Ursus maritimus", "technology": "ARGOS", "vendor": "telonics.com", "sensors": ["temperature_index","movement_60s","movement_24h"], "terminated":"" }' > seed/tracking/polarbear_tagging-2013-09-13.json
```


#### Initital POST
```sh
curl -iknXPOST http://api:9393/tracking/deployment?overwrite=true -H "Content-Type: application/json" -d@seed/tracking/deployment/polarbear-deployment-2013-09-13.json
```

Migrate