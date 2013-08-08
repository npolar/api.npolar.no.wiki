The API [Core](https://github.com/npolar/api.npolar.no/wiki/Core) is minimalist by design.

API endpoints are constructed like [lego](http://lego.dk) blocks by connecting a [Npolar::Api::Core](https://github.com/npolar/api.npolar.no/wiki/Core) instance with a [Storage](https://github.com/npolar/api.npolar.no/wiki/Storage) object and assembling
other [middleware](https://github.com/npolar/api.npolar.no/wiki/Middleware) for security, validation, search/indexing, logging, transformation, etc.

All heavy lifting is done by Rack middleware, some of the most important are listed below. 

## Authorizer
[Authorizer](https://github.com/npolar/api.npolar.no/wiki/Authorizer) provides simple (but pluggable) role-based access control

## Solrizer
[Solrizer](https://github.com/npolar/api.npolar.no/wiki/Solrizer) provides search capabilities to any collection, using [Apache Solr](http://lucene.apache.org/solr/).

