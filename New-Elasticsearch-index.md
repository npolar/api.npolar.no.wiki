Indexing Elasticsearch is done via a CouchDB river:
* https://github.com/elasticsearch/elasticsearch-river-couchdb

## Create index

```json
$ curl -XPUT http://elastic.example.com:9200/polarbear -d@search/elasticsearch/index/standard.json
```

## Create mapping (and index **type**)

```json 
curl -XDELETE 'elastic.example.com:9200/_river/polarbear_interaction_river
```

```json
curl -XPUT http://elastic.example.com:9200/polarbear/_mapping/interaction -d@search/elasticsearch/mapping/polarbear/interaction.json
```


Create river
============

```json
curl -XPUT 'elastic.example.com:9200/_river/polarbear_interaction_river/_meta' -d '{
    "type" : "couchdb",
    "couchdb" : {
        "host" : "elastic.example.com",
        "port" : 5984,
        "db" : "polarbear_interaction",
        "filter" : null
    },
    "index" : {
        "index" : "polarbear",
        "type" : "interaction",
        "bulk_size" : "100",
        "bulk_timeout" : "10ms"
    }
}'
```