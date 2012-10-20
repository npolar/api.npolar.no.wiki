A guide to publishing a new API endpoint with CouchDB storage

Our new API is a intended as a JSONP backend for autocomplete searches of GCMD Concepts (Keywords).

We assume that the API runs on https://api.example.com, CouchDB on https://couchdb.example.com:6984 

Collection: https://api.example.com/gcmd/concept

### ~/.netrc (for curl)
For convenient [curl](http://curl.haxx.se/) usage, add the following to your `chmod 600`'ed `~/.netrc`
```json
machine api.example.com login username1 password password1
machine couchdb.example.com login username2 password password2
```

### Create CouchDB database
```json
$ curl -kn -X PUT https://couchdb.example.com:6984/gcmd_concept
{"ok":true}
```

### /gcmd/concept
```ruby
#config.ru for the API on api.example.com
map "/gcmd" do
  map "/concept" do
    run Npolar::Api::Core.new(Gcmd::Concept.new, :storage => Npolar::Storage::Couch.new("gcmd_concept"))
  end
end
```

Test that you get an empty collection (`[]`) with
```json
$ curl -XGET http://api.npolar.no/gcmd/concept/.json
[]
```

Note that the convenient `Npolar::Storage::Couch.new("gcmd_concept")` only works if you set the `NPOLAR_API_COUCHDB` environmental variable, as explained in [Configuration](https://github.com/npolar/api.npolar.no/wiki/Configuration).

Hint
```
ssh api@api.example.com 
```
... or `ssh api.example.com` with you regular user and do `sudo su - api` to change to the `api` user

### Auth
For authentication and authorization, we are going to use the [Authorizer](https://github.com/npolar/api.npolar.no/wiki/Authorizer) with a CouchDB user database.

Add Authorizer

```ruby
    use Npolar::Rack::Authorizer, { :auth => Npolar::Auth::Couch.new("api_user"), :system => "gcmd",
      :except? => lambda {|request| ["GET", "HEAD"].include? request.request_method }
    }
    run Npolar::Api::Core.new(Gcmd::Concept.new, :storage => Npolar::Storage::Couch.new("gcmd_concept"))
```

Add `gcmd` to your user's roles like this (excerpt):
```json
"roles":{"gcmd":["editor"]}
```
