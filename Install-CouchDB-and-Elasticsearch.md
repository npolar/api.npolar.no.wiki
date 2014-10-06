## CouchDB
``sudo apt-get install couchdb``
* Or: [CouchDB](https://launchpad.net/~couchdb/+archive/ubuntu/stable) installation

## Elasticsearch
* [Elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-repositories.html) installation
* [CouchDB River Plugin](https://github.com/elasticsearch/elasticsearch-river-couchdb) (for automatic indexing of CouchDB-backed APIs)
```sh
sudo apt-get openjdk-7-jre
wget -qO - http://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elasticsearch.org/elasticsearch/1.3/debian stable main" >> /etc/apt/sources.list.d/elasticesearch.list
sudo apt-get update && apt-get install elasticsearch
sudo update-rc.d elasticsearch defaults 95 10
sudo /etc/init.d/elasticsearch start
sudo /usr/share/elasticsearch/bin/plugin --install mobz/elasticsearch-head
sudo /usr/share/elasticsearch/bin/plugin --install elasticsearch/elasticsearch-river-couchdb/2.3.0
sudo service elasticsearch restart
```

## LDAP
* LDAP (e.g. OpenLDAP):
  `sudo apt-get install slapd ldap-utils`
```