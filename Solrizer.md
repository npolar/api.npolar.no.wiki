The [Solrizer](https://github.com/npolar/api.npolar.no/blob/master/lib/npolar/rack/solrizer.rb) is Rack middleware for searching and indexing documents with [Apache Solr](http://lucene.apache.org/solr/).

**Indexing**
The Solrizer intercepts **edits** (`POST`, `PUT`, and `DELETE`) and updates the search index after a succesful save or delete by the [Core].

**Searching**
