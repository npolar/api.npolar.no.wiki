A guide to publishing a new API with CouchDB storage

Our new API is a intended as a JSONP backend for autocomplete searches of GCMD Concepts (Keywords).
We assume that the API runs on https://api.example.com, CouchDB on https://couchdb.example.com:6984 

Collection URI: "/gcmd/concept"

## First

### ~/.netrc
```json
machine api.example.com login username1 password password1
machine couchdb.example.com login username2 password password2
```

### Create CouchDB
```json
$ curl -kn -X PUT https://couchdb.example.com:6984/gcmd_concept
{"ok":true}
```

## Second

```ruby
#config.ru for the API on api.example.com
map "/gcmd" do
  map "/concept" do
    run Npolar::Api::Core.new(Gcmd::Concept.new, :storage => Npolar::Storage::Couch.new("gcmd_concept"))
  end
end

Hint
```
ssh api@example.com (or `ssh example.com` with you regular user and do `sudo su - api`")
```
