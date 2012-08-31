The [Authorizer]() is Rack middleware for role-based access control.

The authorizer restrict **edits** (`POST`, `PUT`, and `DELETE`) to those with a `editor` role, in a specified `system`. (By default reads are not subject to access control.)

The authorizer performs authentication and authorization using lambda functions
**Authentication**
``` ruby
# default authenticated?
lambda {|auth, request| auth.match? (request.username, request.password)}
```
**Authorization**
``` ruby
# default authorized?
lambda {|auth, system, request|
 # DELETE, POST, PUT: auth.roles? "writer sysadmin"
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

### CouchDB

**Roles**

`Npolar::Auth::Couch`

``` json
{ "id": "datacenter-sysadmin", "type": "group", "systems": ["api"], "roles": { "api": ["sysadmin"]}}
```

``` json
{ "id": "user1", "type": "person", "groups": ["datacenter-sysadmin"],
"roles": {"system2": ["reader"],"system3": ["editor"]}, "userPassword": "SSHA1"
}
```