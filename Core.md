The API [core]() is an intentionally minimalist request handler, where as much logic as possible is pluggable.

The core acts as a gatekeeper for requests. If everything is allright it just forwards requests to a storage backend that creates the response, including status code. Otherwise it feeds clients one of a rich arsenal of HTTP [status codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) along with a JSON error document.

Common statuses like `200` OK, `201` Created, `404` Not found is handled by the [Storage](https://github.com/npolar/api.npolar.no/wiki/Storage) object, while `401`/`403` is handled by the [Authorizer](https://github.com/npolar/api.npolar.no/wiki/Authorizer)).

The core responds with
* `405` if request method is banned
* `406` if request format is unsupported
* `412` if validation or other precondition fails
* `415` if POST or PUT document is in an unsupported format

### Example: POSTing foo/bad
``` sh
$ curl -XPOST -H "Content-Type: foo/bad" http://localhost:9393/metadata/dataset
```
```http
HTTP/1.1 415 Unsupported Media Type
{"error":{"status":415,"reason":"Unsupported Media Type","explanation":"This API endpoint does not accept documents in 'bad' format, acceptable POST formats are: 'json'","uri":"http://localhost:9393/metadata/dataset","id":null,"host":"birkafjell","method":"POST","level":3,"agent":"curl/7.22.0 (x86_64-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3","path":"/metadata/dataset","params":{"format":""},"format":"*","username":"","time":"2012-07-06T11:42:11+02:00","ip":"127.0.0.1"}}
```