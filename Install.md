## Requirements
* Linux
* Ruby >= 1.9.3 (recommended via single user RVM setup)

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

### Checkout source
``` sh
sudo su - api
git clone git://github.com/npolar/api.npolar.no.
cd api.npolar.no
bundle install --binstubs
```