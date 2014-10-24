## CouchDB
* Quick:``sudo apt-get install couchdb``
* Recommended: [CouchDB](https://launchpad.net/~couchdb/+archive/ubuntu/stable) installation

## Elasticsearch
* [Elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-repositories.html) installation
* [CouchDB River Plugin](https://github.com/elasticsearch/elasticsearch-river-couchdb) (for automatic indexing of CouchDB-backed APIs)
```sh
sudo apt-get openjdk-7-jre # Java
wget -qO - http://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elasticsearch.org/elasticsearch/1.3/debian stable main" >> /etc/apt/sources.list.d/elasticesearch.list
sudo apt-get update && apt-get install elasticsearch
sudo update-rc.d elasticsearch defaults 95 10
sudo /usr/share/elasticsearch/bin/plugin --install mobz/elasticsearch-head
sudo /usr/share/elasticsearch/bin/plugin --install elasticsearch/elasticsearch-river-couchdb/2.3.0
sudo /usr/share/elasticsearch/bin/plugin --install elasticsearch/elasticsearch-analysis-icu/2.3.0
sudo service elasticsearch start
```

## LDAP
* LDAP (e.g. OpenLDAP):
  `sudo apt-get install slapd ldap-utils`
```