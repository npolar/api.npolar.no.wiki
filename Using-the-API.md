Assuming [`/api/user`](http://localhost:9393/api/user) runs a `Npolar::Api::JsonApi` instance

## Curl
### Create
``` bash
curl -X PUT http://localhost:9393/api/user/user1.json -d'{"id": "user1", "name":"User One"}'
curl -X PUT http://localhost:9393/api/user/userH -d'{"id": "user1", "name":"User Header"}' -H "Content-Type: application/json"
```

``` http
HTTP/1.1 201 Created
```

``` json
{"_id":"user1","_rev":"1-11d350c05b4b5e347b7cec0788209182","id":"user1","name":"User One"}
```


### Retrieve
``` bash
curl -X GET http://localhost:9393/api/user/user1 -H "Accept: application/json"
curl -X GET http://localhost:9393/api/user/user1.json > /tmp/user1.json
```

### Update
``` bash
$ curl -i -d@/tmp/user1.json -X PUT http://localhost:9393/api/user/user1.json?rev=1-11d350c05b4b5e347b7cec0788209182
```

``` json
{"_id":"user1","_rev":"2-88f8e7380e5b7fe6fd04c6b7976af6ab","id":"user1","name":"User One"}
```

``` http
HTTP/1.1 201 Created
```
Noting but a conflict error happens if you attempt to update without revision or with the wrong revision
``` bash
$ curl -i -X PUT http://localhost:9393/api/user/user1.json -d@/tmp/user1.json
```

``` http
HTTP/1.1 409 Conflict
```

### Delete
``` bash
curl -XDELETE http://localhost:9393/api/user/user1?rev=1-021a6c10e646c186d1b1f3f3c8212c72
```
Attempting to delete without a revision
``` bash
curl -XDELETE http://localhost:9393/api/user/user1
```
``` http
HTTP/1.1 409 Conflict
```