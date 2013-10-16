Production: [http://api.npolar.no/tracking](http://api.npolar.no/tracking/?q=)

### Create database

```sh
$ curl -nXPUT couchdb:5984/tracking
```
### Create search index core

```sh

```

### Create service
```sh
$ curl -nXPUT https://api.npolar.no/service/tracking-api -H "Content-Type: application/json" -d@seed/service/tracking-api.json
```
Service seed: [tracking-deployment-api.json ](https://github.com/npolar/api.npolar.no/blob/master/seed/service/tracking-api.json )

### Publish data
