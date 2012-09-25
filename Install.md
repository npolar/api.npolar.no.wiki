## Requirements
* Linux
* Ruby >= 1.9.3 (preferably via [RVM](https://rvm.io/rvm/install/#explained))

## Development
Just do
``` sh
git clone git@github.com:npolar/api.npolar.no.git # Read+Write git clone
cd api.npolar.no
bundle install
bundle exec shotgun -d # http://localhost:9393
rspec
```
Then: [Configuration]

## Production
In a production environment, we recommend running the API on Linux with a dedicated **api** user that also makes it easy to isolate the Ruby environment from other applications, via [RVM](https://rvm.io/). For serving HTTP we recommend [Unicorn](http://unicorn.bogomips.org/) + [nginx](http://nginx.org/).

### 1. Create "api" user 
On your preferred Linux distribution
``` sh
# sudo useradd -m -G users,wheel -s /bin/bash api
```

### 2. Install Ruby 1.9.3-head via RVM
``` sh
sudo su - api && cd ~
curl -L https://get.rvm.io | bash -s stable
echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bashrc
source ~/.bashrc
rvm requirements # Important: Install additional dependencies through your Linux package manager
rvm list known
rvm install 1.9.3-head
```

``` sh
[api@machine ~]$ which ruby
~/.rvm/rubies/ruby-1.9.3-head/bin/ruby

```
### 3. Checkout source
``` sh
cd ~
git clone git://github.com/npolar/api.npolar.no.git #  Read-Only git clone
cd api.npolar.no
bundle install --binstubs
```


#### Add startup service
Create a **init.d** script
``` sh
# cp /home/api/api.npolar.no/example/install/etc/init.d/api.npolar.no /etc/init.d/
```
Now `root` can start the API [Unicorn](https://github.com/npolar/api.npolar.no/blob/master/example/install/unicorn.rb) service **manually** 
The API [running on Unicorn] should now be available on port `9000`

``` sh 
# service api.npolar.no start
```
However, what you want is probably to install a startup script.

### 5. Run via nginx
Firstoff, [install nginx](http://wiki.nginx.org/Install)


## Configuration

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