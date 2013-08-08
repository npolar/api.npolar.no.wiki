[JSON](http://json.org) API with CouchDB storage
``` ruby
# config.ru
map "/arctic/animal" do 
  run Npolar::Api::Core.new(nil, { :storage => Npolar::Storage::Couch.new("https://username:password@localhost:6984/arctic_animal") }) 
end
```