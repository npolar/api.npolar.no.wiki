After finishing the installation outlined below, you can setup a [new API](New API).

## Server software
Instructions here are tested on [Ubuntu Server](http://www.ubuntu.com/download/server) 14.04 LTS.

**CouchDB**

[CouchDB installation](https://launchpad.net/~couchdb/+archive/ubuntu/stable)

**Linux dependencies**
``` sh
sudo apt-get install git libxml2-dev libxslt-dev openjdk-7-jre

```
Java (openjdk* above) is needed for Elasticsearch.

**Elasticsearch**

[Elasticsearch installation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-repositories.html
) search.

For automatic indexing of CouchDB-backed APIs, install the [CouchDB River Plugin](https://github.com/elasticsearch/elasticsearch-river-couchdb).

For LDAP-backed authorization, install OpenLDAP
```sh
apt-get install ldap-utils slapd
```

## Development
### Ruby (via RVM)

``` sh
curl -L https://get.rvm.io | bash -s stable --autolibs=enabled --ruby=2.1
source ~/.bashrc # Load RVM path info into the terminal
```

### ENV
``` sh
echo 'export NPOLAR_API_COUCHDB=https://username:password@couchdb.example.com:6984' >> ~/.bashrc
echo 'export NPOLAR_API_ELASTICSEARCH=elasticsearch.example.com' >> ~/.bashrc

```

### Sources
```sh
git clone https://github.com/npolar/api.npolar.no.git
# git clone git@github.com:npolar/api.npolar.no.git # Read+Write git clone, requires .ssh key
cd api.npolar.no
cp config/ldap.json_dist config/ldap.json # && nano ldap.json
bundle install
rspec
shotgun # http://localhost:9393
```
## Production
Overview
* Use [nginx](http://nginx.org/) + [Unicorn](http://unicorn.bogomips.org/)
* Use a read-only `git clone git://github.com/npolar/api.npolar.no.git`
* Use a dedicated `api` user
* Use `bundle install --binstubs`
* Create a **init.d** script and make sure that the API starts on reboot
* Remove `sudo` from api user after install

Links
* [nginx installation](http://wiki.nginx.org/Install)
* [configuration examples](https://github.com/npolar/api.npolar.no/blob/master/example/install).

Quickstart
```sh
sudo useradd -m -G users,sudo -s /bin/bash api
sudo su - api && cd ~
git clone git://github.com/npolar/api.npolar.no.git
bundle install --binstubs
sudo cp ~/api.npolar.no/example/install/etc/init.d/api.npolar.no /etc/init.d/
```

Now `root` can control the API [Unicorn](https://github.com/npolar/api.npolar.no/blob/master/example/install/unicorn.rb) service **manually**.

The following starts the API (served by Unicorn) on port `9000`
``` sh
sudo service api.npolar.no start
```

For automatic startup on boot, do  
```sh
sudo update-rc.d api.npolar.no defaults
```
(On CentOS: `chkconfig --add api.npolar.no`)


Restart the API on Unicorn without affecting other services you run on nginx
``` sh
# service api.npolar.no restart
```