A guide to publishing a new API with CouchDB storage

Our new API is a intended as a JSONP backend for autocomplete searches of GCMD Concepts (Keywords).
We assume that the API runs on https://api.example.com, CouchDB on https://couchdb.example.com:6984 

Collection URI: "/gcmd/concept"

## First

### Edit ~/.netrc
```
machine api.example.com login username1 password password1
machine couchdb.example.com login username2 password password2
```

### Create CouchDB
```bash
$ curl -kn -X PUT https://dbmaster.data.npolar.no:6984/gcmd_concept
{"ok":true}
```