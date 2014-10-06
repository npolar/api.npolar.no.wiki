After finishing the installation outlined below, you can setup a [new API](New API).

Before you begin, you need to [[Install CouchDB and Elasticsearch]].

Instructions here are tested on [Ubuntu Server](http://www.ubuntu.com/download/server) 14.04 LTS.

## Development
### Ruby (via RVM)
``` sh
sudo apt-get install curl git
curl -L https://get.rvm.io | bash -s stable --autolibs=enabled --ruby=2.1
source ~/.bashrc # Load RVM path info into the terminal
```

### git clone
```sh
sudo apt-get install libxml2-dev libxslt-dev
# git clone git@github.com:npolar/api.npolar.no.git # Read+Write git clone, requires .ssh key
git clone https://github.com/npolar/api.npolar.no.git
cd api.npolar.no
bundle install
```
### Configuration
Configuration is done via environmental variables, run
``./bin/npolar-api-configure`` setup these. The tool will create a `config/env` file and add a `source` of this file to `~/.bashrc`

### Bootstrap
Before you you can start the API, you need to bootstrap the Service API and set a sysadmin user.

Authorization. Unless you have a development LDAP instance, select CouchDB as authorization backend.

Seed file for the Service API: https://github.com/npolar/api.npolar.no/blob/master/seed/service/service-api.json

```sh
./bin/npolar-api-bootstrap
```

**Start**
```
cd ~/api.npolar.no
bundle exec shotgun # http://localhost:9393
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