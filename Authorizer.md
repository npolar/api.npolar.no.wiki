`Npolar::Auth::Authorizer` is Rack middleware for system- and role-based access control.

The authorizer performs authentication and authorization using lambda functions.

**Authentication**
``` ruby
# default authenticator
lambda {|auth, request| auth.match? (request.username, request.password)
}
```
**Authorization**
``` ruby
# default authorizer
lambda {|auth, system, request|
#
}
```

### Use
``` ruby
use Npolar::Auth::Authorizer, { :auth => auth, :system => system }
```

The `:auth` backend should implement the following methods

``` ruby
def match?(*args) end
def roles(system) end
```
