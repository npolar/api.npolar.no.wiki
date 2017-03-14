#### Official Norwegian names in Dronning Maud Land

* [**GeoJSON**](http://api.npolar.no/placename/?q=&filter-area=Dronning+Maud+Land&filter-status=official&fields=type,geometry,name.@value,texts,properties&format=geojson&limit=all&sort=properties.label)
* [**JSON**](http://api.npolar.no/placename/?q=&filter-area=Dronning+Maud+Land&filter-status=official&fields=name:name.@value,latitude,longitude,texts&format=json&limit=all&sort=properties.label&variant=array)
* [**TSV**](
http://api.npolar.no/placename/?q=&filter-area=Dronning+Maud+Land&filter-status=official&fields=name:name.@value,latitude,longitude,texts&format=csv&limit=all&sort=properties.label)


# WARNING
All queries below are deprecated

### GeoJSON
[**Svalbard names GeoJSON**](http://api.npolar.no/placename/?q=&format=geojson&fields=latitude:north,longitude:east,title,terrain,updated,approved,country,location,ident&filter-approved=true&filter-location=Svalbard&limit=100)

[**Jan Mayen names GeoJSON**](http://api.npolar.no/placename/?q=&format=geojson&fields=latitude:north,longitude:east,title,terrain,updated,approved,country,location,ident&filter-approved=true&filter-location=Jan+Mayen&limit=100)


[**Approved Svalbard names as CSV**](
http://api.npolar.no/placename/?q=&filter-location=Svalbard&filter-approved=true&fields=ident,title,north,east,origin,definition&format=csv&limit=100)

[**Alias latitude/longitude for north/east**](
http://api.npolar.no/placename/?q=&fields=latitude:north,longitude:east,title,ident&format=csv&limit=100)

[**GeoJSON of glaciers**]
(http://api.npolar.no/placename/?q=&format=geojson&fields=latitude:north,longitude:east,title,terrain,updated,approved,country,newer_approved,ident_replaced_by,location,terrain_id&filter-approved=true&filter-terrain=Isbre&limit=1500)

[**Preview GeoJSON on map**]
(http://api.npolar.no/placename/?q=&format=&fields=latitude:north,longitude:east,title,terrain,updated,approved,country,newer_approved,ident_replaced_by,location,terrain_id&filter-approved=true&filter-terrain=Isbre&limit=1500&map)
---
Note: Get all names by changing the limit paramater to e.g. `limit=9999` 