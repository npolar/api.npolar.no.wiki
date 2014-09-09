## Create index

```json
$ curl -XPUT http://elastic.example.com:9200/polarbear -d '{
    "index" : {
        "analysis" : {
            "analyzer" : {
                "default" : {
                    "type" : "keyword",
                    "tokenizer" : "standard",
                    "filter" : ["standard", "asciifolding"]
                }
            }
        }
    }
}'
```

## Create mapping

```json 
curl -XDELETE 'elastic.example.com:9200/_river/polarbear
```

```json
curl -XPUT http://elastic.example.com:9200/polarbear/_mapping/interaction -d@search/elasticsearch/mapping/polarbear/interaction.json
```

Create river
============

```json
curl -XPUT 'elastic.example.com:9200/_river/polarbear/_meta' -d '{
    "type" : "couchdb",
    "couchdb" : {
        "host" : "elastic.example.com",
        "port" : 6984,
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