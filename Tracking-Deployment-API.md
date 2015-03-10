The [Tracking Deployment API](http://api.npolar.no/tracking/deployment/?q=) contains metadata about tracking platform deployments:
* When was a device `deployed` and `terminated`?
* What kind of `object` is it?
* Which `species`? Which `individual`?
* What tracking `technology` was used?
* What is the `platform` identifier?
* Which sensors are attached to the platform? 
* Who is `vendor` for the `platform` and which model is it?

### Useful queries
**Current (not-terminated) platforms**
* [Arctic fox](http://api.npolar.no/tracking/deployment/?limit=1000&q=&fields=technology,platform,deployed&filter-
object=Arctic+fox&format=csv&sort=platform&not-terminated=0..)
