A guide to publishing a new API endpoint with CouchDB storage and Solr search

Our new API is a intended as a JSONP backend for autocomplete searches of GCMD Concepts (Keywords).

### Step 1
[Setup a new API](https://github.com/npolar/api.npolar.no/wiki/New-CouchDB-API) (storage and authorization) 

### Step 2
Create data collection
```bash
~/github.com/api.npolar.no$ ./bin/gcmd_concepts_to_json > /tmp/gcmd-concepts.json
```
### Step 3
Publish collection
```sh
$ curl -nX POST http://localhost:9393/gcmd/concept/.json -d@/tmp/gcmd-concepts.json -H "Content-Type: application/json"
```
**Warning**: All sorts of bad things will happen if you omit the `Content-Type: application/json` header.