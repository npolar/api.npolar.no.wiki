A guide to publishing a dataset into a new API endpoint

Our new API is a intended as a JSONP backend for autocomplete searches of GCMD Concepts (Keywords).

### Step 1
[Setup a new API](https://github.com/npolar/api.npolar.no/wiki/New-CouchDB-API) (storage and authorization) 

### Step 2
Create data collection 
```bash
$ ./bin/gcmd_concepts_to_json > ~/.gcmd/concepts/7.0/gcmd-concepts.json

```
(Case you wonder, this binary is bundled into the API `bin` folder via the [Ruby GCMD library](https://github.com/npolar/gcmd))

### Step 3
Publish collection using the APIs support for multi-document POSTing:
```sh
$ curl -nkX POST http://api.npolar.no/gcmd/concept/.json -d @/home/api/.gcmd/concepts/7.0/gcmd-concepts.json -H "Content-Type: application/json"
```
**Warning**: All sorts of bad things will happen if you omit the `Content-Type: application/json` header.

### Step 4
Enjoy
6b59443653ef3e59b0a50d4370000762