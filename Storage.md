`Npolar::Api::Core` delegates requests to a storage object.
A store class needs to implement the following signatures:

``` ruby
def delete(id, params={}) # end
def get(id, params={}) # end
def head(id, params={}) # end
def post(data, params={}) # end
put(id, data, params={}) # end

```
* [CouchDB](https://github.com/npolar/api.npolar.no/blob/master/lib/npolar/storage/couch.rb)