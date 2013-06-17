Given invalid data, the API should respond with HTTP status 422 "Unprocessable Entity".

The easiest way to add validation to your API is to inject a Model with a `#valid?` method into the storage object.

```ruby
storage = Npolar::Storage::Couch.new("my_db")
storage.model = MyModel.new # Should implement :valid? and :errors
run Npolar::Api::Core.new(nil, { :storage => storage })
```