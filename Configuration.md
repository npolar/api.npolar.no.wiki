Make sure to read about configuration in the [README](https://github.com/npolar/api.npolar.no/blob/master/README.md#configuration) first :)
#### Edit config.ru
Create and edit `config.ru`, this is covered in the [README](https://github.com/npolar/api.npolar.no/blob/master/README.md)

#### Export passwords
Set **passwords** in `~/.bashrc`
``` bash
export GCMD_HTTP_USERNAME=username
export GCMD_HTTP_PASSWORD=password
export NPOLAR_API_SOLR=http://localhost:8993/solr/
export NPOLAR_API_COUCHDB=https://username:password@localhost:6984
```