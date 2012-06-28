Assuming [`/api/user`](http://localhost:9393/api/user) runs a `Npolar::Api::JsonApi` instance

## Curl
#### Create
Either one
``` bash
curl -X PUT http://localhost:9393/api/user/user1.json -d'{"id": "user1", "name":"User One"}'
curl -X PUT http://localhost:9393/api/user/userH -d'{"id": "user1", "name":"User Header"}' -H "Content-Type: application/json"
```
Headers
``` http
HTTP/1.1 201 Created
```
Body
``` json
{"_id":"user1","_rev":"1-11d350c05b4b5e347b7cec0788209182","id":"user1","name":"User One"}
```


#### Retrieve
``` bash
curl -X GET http://localhost:9393/api/user/user1 -H "Accept: application/json"
curl -X GET http://localhost:9393/api/user/user1.json
```

#### Update
``` bash
curl -X PUT http://localhost:9393/api/user/user1?rev=1-021a6c10e646c186d1b1f3f3c8212c72 -d {''}
```

Attempting to update without revision leads to conflict
``` bash
$ curl -i -X PUT http://localhost:9393/api/user/user1.json -d'{"id": "user1", "name":"User One"}'
```

``` http
HTTP/1.1 409 Conflict
```

#### Delete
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