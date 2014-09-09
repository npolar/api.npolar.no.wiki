## Requirements
* Linux (or *BSD)
* Ruby >= 1.9.3 (preferably via [RVM](https://rvm.io/rvm/install/#explained))

Here's how you might install Ruby
``` sh
curl -L https://get.rvm.io | bash -s stable
echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bashrc
source ~/.bashrc
#rvm list known
rvm install 1.9.3
```



## Development
Just do
``` sh
git clone git@github.com:npolar/api.npolar.no.git # Read+Write git clone
cd api.npolar.no
bundle install
bundle exec shotgun -d # http://localhost:9393
rspec
```
Next: [Configuration](https://github.com/npolar/api.npolar.no/wiki/Configuration)

## Production
In a production environment, we recommend running the API on Linux with a dedicated **api** user that also makes it easy to isolate the Ruby environment from other applications, via [RVM](https://rvm.io/). For serving HTTP we recommend [Unicorn](http://unicorn.bogomips.org/) + [nginx](http://nginx.org/).

### 1. Create "api" user 
On your preferred Linux distribution
``` sh
sudo useradd -m -G users,wheel -s /bin/bash api
```

### 2. Install Ruby 1.9.3-head via RVM
See above, remember to become "api" first
  sudo su - api && cd ~

check your ruby like this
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

### 4. Initial configuration
See: [Configuration](https://github.com/npolar/api.npolar.no/wiki/Configuration)

### 5. Startup service
Create a **init.d** script

``` sh
# cp /home/api/api.npolar.no/example/install/etc/init.d/api.npolar.no /etc/init.d/
```

Now `root` can control the API [Unicorn](https://github.com/npolar/api.npolar.no/blob/master/example/install/unicorn.rb) service **manually**. The following starts the API (served by Unicorn) on port `9000`
``` sh
sudo service api.npolar.no start
```
Now, make sure that the API starts on reboot.

On Debian/Ubuntu: `sudo update-rc.d api.npolar.no defaults`
On CentOS: `chkconfig --add api.npolar.no`

### 6. Run via nginx
Firstoff, [install nginx](http://wiki.nginx.org/Install)

### 7. Update
Later, you often need to update source with `git pull`

Restart the API on Unicorn without affecting other services you run on nginx
``` sh 
# service api.npolar.no restart
```

Now, setup a [[New API]]