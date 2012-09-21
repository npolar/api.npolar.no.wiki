## Requirements
* Linux
* Ruby >= 1.9.3 (preferably via [RVM](https://rvm.io/rvm/install/#explained))

## Development
Just do
``` sh
git clone git://github.com/npolar/api.npolar.no && cd api.npolar.no
bundle install
bundle exec shotgun
```

## Production
In a production environment, we recommend running the API on Unicorn via Nginx.

### Create "api" user 
On your preferred Linux distribution
``` sh
```

### Ruby via RVM
``` sh
cd /home/api && curl -L https://get.rvm.io | bash -s stable
```
### Checkout source
``` sh
sudo su - api
git clone git://github.com/npolar/api.npolar.no.
cd api.npolar.no
bundle install --binstubs
```