The API [Core](https://github.com/npolar/api.npolar.no/blob/master/lib/npolar/api/core.rb) is a HTTP request handler for manipulating documents in a collection.
Each API endpoint runs its own core instance, allowing for customization of each collection's behavior.

The core's main task is to route requests to a [Storage](https://github.com/npolar/api.npolar.no/wiki/Storage) object that does the real work, including returning a Rack-style HTTP response triplet consisting of
* [status code](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)
* headers
* body (responding to `#each`)

Common statuses like `200 OK`, `201 Created`, `404 Not found` are therefore **not** originating from the core. Likewise auth* failures (`401`/`403`) are returned from a [Authorizer](https://github.com/npolar/api.npolar.no/wiki/Authorizer)) or other security middleware.

The following are the most important error statuses returned by the core, with a JSON error document:
* `405` if request method is banned
* `406` if request format is unsupported
* `412` if validation or other precondition fails
* `415` if POST or PUT document is in an unsupported format
* `422` if the POST or PUT body is unprocessable (gibberish) for the storage

### Example: POSTing foo/bad
``` sh
$ curl -XPOST -H "Content-Type: foo/bad" http://localhost:9393/metadata/dataset
```
```http
HTTP/1.1 415 Unsupported Media Type
{"error":{"status":415,"reason":"Unsupported Media Type","explanation":"This API endpoint does not accept documents in 'bad' format, acceptable POST formats are: 'json'","uri":"http://localhost:9393/metadata/dataset","id":null,"host":"birkafjell","method":"POST","level":3,"agent":"curl/7.22.0 (x86_64-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3","path":"/metadata/dataset","params":{"format":""},"format":"*","username":"","time":"2012-07-06T11:42:11+02:00","ip":"127.0.0.1"}}
```