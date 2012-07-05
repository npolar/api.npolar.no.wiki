`Npolar::Api::Core` delegates requests to a storage object.
A store class needs to implement the following signatures:

``` ruby
def delete(id, params={}) # end
def get(id, params={}) # end
def head(id, params={}) # end
def post(data, params={}) # end
put(id, data, params={}) # end
```