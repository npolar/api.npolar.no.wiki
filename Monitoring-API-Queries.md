DRAFT

Monitoring data consists of three types of documents
* Indicators
* Parameters
* Timeseries (each document typically holds 1 value for 1 variable for 1 year)

## Traversing

The relations between these are in kept in links from child to parent
* from a parameter to its indicator (links.rel="indicator")
* from a timeseries to its parameter (links.rel="parameter")

1. [**Indicator** `50166d56`](http://apptest.data.npolar.no:9000/monitoring/50166d56-5c3b-5775-a28d-4dd79c83ca13)

2. [**Parameters** for indicator 50166d56](http://apptest.data.npolar.no:9000/monitoring/?q=&filter-collection=parameter&filter-links.href=http://apptest.data.npolar.no:9000/monitoring/50166d56-5c3b-5775-a28d-4dd79c83ca13&filter-links.rel=indicator) (filter-links.href=...50166d56...&filter-links.rel=indicator)

3. [**All data** for parameter a6e2c395](http://apptest.data.npolar.no:9000/monitoring/?q=&filter-collection=dataseries&filter-links.href=http://apptest.data.npolar.no:9000/monitoring/a6e2c395-9e40-5703-af8b-be1ac1a456f6&filter-links.rel=parameter)

4. [**A specific dataseries** for parameter a6e2c395](http://apptest.data.npolar.no:9000/monitoring/?q=&filter-collection=parameter&filter-links.href=http://apptest.data.npolar.no:9000/monitoring/a6e2c395-9e40-5703-af8b-be1ac1a456f6&filter-links.rel=parameter)
