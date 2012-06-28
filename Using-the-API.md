Assuming [`/api/user`](http://localhost:9393/api/user) runs a `Npolar::Api::JsonApi` instance

# Curl
## Create
### PUT
``` bash
curl -i -X PUT http://localhost:9393/api/user/user1.json -d'{"id": "user1", "name":"User One"}'
curl -i -X PUT http://localhost:9393/api/user/userH -d'{"id": "user1", "name":"User Header"}' -H "Content-Type: application/json"
```

``` http
HTTP/1.1 201 Created
```

``` json
{"_id":"user1","_rev":"1-11d350c05b4b5e347b7cec0788209182","id":"user1","name":"User One"}
```
### POST
Use `POST` if you don't want to provide your own id
``` bash
curl -X POST -d@/tmp/some_user.json -i http://localhost:9393/api/user -H "Content-Type: application/json"
```

## Retrieve
``` bash
curl -X GET http://localhost:9393/api/user/user1 -H "Accept: application/json"
curl -X GET http://localhost:9393/api/user/user1.json > /tmp/user1.json
```
List of ids: [/api/user/.json](http://localhost:9393/api/user/.json)
## Update
``` bash
curl -i -d@/tmp/user1.json -X PUT http://localhost:9393/api/user/user1.json
```

``` json
{"_id":"user1","_rev":"2-88f8e7380e5b7fe6fd04c6b7976af6ab","id":"user1","name":"User One"}
```

``` http
HTTP/1.1 201 Created
```
The above works *once* because `/tmp/user1.json` contains the correct revision. If you replay the PUT, you will get a 409 Conflict error.
``` bash
curl -i -X PUT http://localhost:9393/api/user/user1.json -d@/tmp/user1.json
curl -i -X PUT http://localhost:9393/api/user/user1.json -d@/tmp/user1.json?rev=wrong

```

``` http
HTTP/1.1 409 Conflict
```

## Delete
``` bash
curl -X DELETE http://localhost:9393/api/user/user1?rev=1-021a6c10e646c186d1b1f3f3c8212c72
```
Attempting to delete without a revision, or with the wrong revision, also leads to conflict
``` bash
curl -X DELETE http://localhost:9393/api/user/user1
```
``` http
HTTP/1.1 409 Conflict
```