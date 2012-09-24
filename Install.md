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

## Production
In a production environment, we recommend running the API on [Unicorn](http://unicorn.bogomips.org/) via [nginx](http://nginx.org/).

### 1. Create "api" user 
On your preferred Linux distribution
``` sh
# sudo useradd -m -G users,wheel -s /bin/bash api
```

### 2. Ruby 1.9.3-head via RVM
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

### 4. Configuration
``` sh
rsync -avP ~/api.npolar.no/example/install/ ~/api.npolar.no/config
ln -s /home/api/api.npolar.no/config/etc/init.d/api.npolar.no /etc/init.d/ 
```

### 5. Start
Manually: `service api.npolar.no start`

