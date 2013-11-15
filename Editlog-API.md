Note: Storage in this API is done via the EditLog middleware (except for pruning log).

Code: https://github.com/npolar/api.npolar.no/commit/8f42bac343b668f44dd9be9f31d326732c15c60b
Production: [http://api.npolar.no/editlog](http://api.npolar.no/editlog/?q=)

### Create database
```sh
$  curl -nXPUT dbmaster.data.npolar.no:5984/api_editlog
```
### Create search index

```sh
$ curl -nXPUT dbmaster.data.npolar.no:9200/editlog
$ cat search/elasticsearch/mapping/editlog.json | curl -nXPUT dbmaster.data.npolar.no:9200/editlog/item/_mapping -d@-
```

### Create service
```sh
$ cat seed/service/editlog-api.json | curl -niXPUT https://api.npolar.no/service/editlog-api -H "Content-Type: application/json" -d@-

```
