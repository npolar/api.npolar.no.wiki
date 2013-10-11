http://api.npolar.no/dataset/?q=

### Seed
Until 2013 npolar.no datasets were kept in RiS (Research in Svalbard)

```sh
$ curl "http://risapi.data.npolar.no/oai?verb=ListRecords&metadataPrefix=dif" > seed/dataset/risapi-dif-2013-09-23.xml
$ curl -niXPOST -d@seed/dataset/risapi-dif-2013-09-23.xml http://api.npolar.no/dataset -H "Content-Type: application/xml"
```