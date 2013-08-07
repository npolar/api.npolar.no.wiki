The [service](http://api.npolar.no/service) API is used to create new APIs.

### Best practice
1. Publish API configuration ([schema](https://github.com/npolar/api.npolar.no/blob/master/schema/api.json)), like https://github.com/npolar/api.npolar.no/blob/master/seed/service/project-api.json

Important keys 
* `path`: the relative (to `base`) API path, like `/project`
* `accepts`: Hash of Mediatype keyed to Schema URI (use "" for no schema) {"application/json": ""}

schema:
 "required": ["id", "schema", "base", "path", "verbs", "formats", "accepts", "lifecycle", "open", "run"],
```javascript
$ curl -niXPUT https://api.npolar.no/service/project-api
-H "Content-Type: application/json"
-d@seed/service/project-api.json
```
2. Create JSON schema, like https://github.com/npolar/api.npolar.no/blob/master/schema/project.json
3. Create model, like https://github.com/npolar/api.npolar.no/blob/master/lib/project.rb
5. Restart API
```
$ sudo su - api
# service api restart
```