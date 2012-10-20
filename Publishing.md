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
POSTed 10292 documents
```
**Warning**: All sorts of bad things will happen if you omit the `Content-Type: application/json` header.

### Step 4
Enjoy
http://api.example.com/gcmd/concept/.json?limit=1A guide to publishing a dataset into a new API endpoint

Our new API is a intended as a JSONP backend for autocomplete searches of GCMD Concepts (Keywords).

### Step 1
[Setup a new API](https://github.com/npolar/api.npolar.no/wiki/New-CouchDB-API) (storage and authorization) 

### Step 2
Create data collection 
```bash
$ ./bin/gcmd_concepts_to_json > /tmp/gcmd-concepts.json
```
(Case you wonder, this binary is bundled into the API `bin` folder via the [Ruby GCMD library](https://github.com/npolar/gcmd))

### Step 3
Publish collection using the APIs support for multi-document POSTing:
```sh
$ curl -nX POST http://api.example.com/gcmd/concept/.json -d@/tmp/gcmd-concepts.json -H "Content-Type: application/json"
POSTed 10292 documents
```
**Warning**: All sorts of bad things will happen if you omit the `Content-Type: application/json` header.

### Step 4
Enjoy :)

**JSON**
[http://api.example.com/gcmd/concept/.json?limit=10](http://api.npolar.no/gcmd/concept/.json?limit=10)

**JSONP**
[http://api.example.com/gcmd/concept/.json?limit=10&callback=jsfx&q=test](http://api.npolar.no/gcmd/concept/.json?limit=10&callback=jsfx&q=test)