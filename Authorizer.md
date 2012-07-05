### Use
``` ruby
use Npolar::Auth::Authorizer, { :auth => auth, :system => system }
```

The `:auth` backend should implement the following methods

``` ruby
def username=username end
def roles(system) end
```
