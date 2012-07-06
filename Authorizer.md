The [Authorizer]() is Rack middleware for role-based access control.

The authorizer's default behavior is to forbid `GET` and `HEAD` requests to users without a `reader` role, and `POST`, `PUT`, and `DELETE` to those with a `writer` role, in a specified system. 

The authorizer performs authentication and authorization using lambda functions:
**Authentication**
``` ruby
# default authenticated?
lambda {|auth, request| auth.match? (request.username, request.password)}
```
**Authorization**
``` ruby
# default authorized?
lambda {|auth, system, request|
 # GET, HEAD: auth.roles.include? "reader writer sysadmin"
 # DELETE, POST, PUT: auth.roles.include? "writer sysadmin"
}
```
If you want different roles or different logic, just inject your own lambdas.

If you use the default lambdas, the `:auth` backend should implement the following methods

``` ruby
def match?(*args) end
def roles(system) end
# optional
def username=username end
def username end
```
## Use
### LDAP
``` ruby
use Npolar::Auth::Authorizer, {
  :auth => Net::LDAP.new { :host => "ldap.local" }, # see ... 
  :system => "system.dn",
  :authenticated? => Npolar::Auth::Ldap.autenticator
}
```