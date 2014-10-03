The [service](http://api.npolar.no/service) API is used to create new APIs.

## Quickstart
For JSON APIs, powered by CoucDB and Elasticsearch, creating a new endpoint is simply done by a PUT of a service document:

```sh
$ curl -niXPUT https://api.npolar.no/service/project-api -H "Content-Type: application/json" -d@seed/service/project-api.json
```
Notice the `-n` flag for using `.netrc` authentication with curl.
In production environments, you will also have to restart your ruby application server.
```
$ sudo su - api
# service api restart
```
## Technical details
When you PUT a service document, the new API is bootstrapped via the [Service.after_lambda](https://github.com/npolar/api.npolar.no/blob/master/lib/service.rb#L14) that in turns calls [Bootstrap#bootstrap(service)](https://github.com/npolar/api.npolar.no/blob/master/lib/npolar/api/bootstrap.rb#L14)

Notice: Bootstrapping currently only works with CouchDB and Elasticsearch.

Service document schema: http://api.npolar.no/schema/api

Service document example: https://github.com/npolar/api.npolar.no/blob/master/seed/service/editlog-api.json

See also [[Validation]] for how to enable JSON schema validation on POST and PUT.