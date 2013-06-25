Given invalid data, the API should respond with HTTP status 422 "Unprocessable Entity".
To make this happen, inject a model with a `#valid?` method into the storage object.

```ruby
storage = Npolar::Storage::Couch.new("my_db")
storage.model = MyModel.new # Should implement :valid? and :errors
run Npolar::Api::Core.new(nil, { :storage => storage })
```

### JSON Schema
Npolar::Validation::MultiJsonSchemaValidator provides JSON schema validation using multiple schemas

```ruby
require "hashie"

class MyModel < Hashie::Mash
  include Npolar::Validation::MultiJsonSchemaValidator
  def schemas
    # external schema URI => path to schema on disk 
    [{"http://example.com/schema/model.json" => "model.json"}]
  end
end
```