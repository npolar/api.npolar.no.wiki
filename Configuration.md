Make sure to read about configuration in the [README](https://github.com/npolar/api.npolar.no/blob/master/README.md#configuration) first :)

#### Edit config.ru
The basics of creating API endpoints by editing `config.ru` is covered in the [README](https://github.com/npolar/api.npolar.no/blob/master/README.md).

* Dependencies
* Workspaces
* Collections
* ENV

#### Passwords
Set **passwords** in `~/.bashrc`
``` bash
export GCMD_HTTP_USERNAME=username
export GCMD_HTTP_PASSWORD=password
export NPOLAR_API_SOLR=http://localhost:8993/solr/
export NPOLAR_API_COUCHDB=https://username:password@localhost:6984
```