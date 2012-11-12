You need a user with the role **sysadmin** for the system **api** to create/modify users.

Passwords are stored salted, Base64-encoded, SHA1-hashed in
`ssha_password`.

Assign roles in a system using a Hash with an Array or roles:
`"roles":{"system1":["editor"]}`

```http
curl -nXPUTs http://api.example.com/user/user1.json -d@user1.json
{"_id":"user1","_rev":"1-1e35b2e11307a8102629968599e532bb","id":"user1","email":"user1@example.com","name":"User One","type":"person","groups":["group1","group2"],"roles":{"system1":["editor"],"system2":["editor"]},"ssha_password":"***************************************************"}
```