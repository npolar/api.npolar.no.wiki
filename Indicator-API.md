There are 3 indicator APIs:
* [/indicator](http://api.npolar.no/indicator/?q=) (metadata)
* [/indicator/parameter](http://api.npolar.no/indicator/parameter/?q=) (metadata)
* [/indicator/timeseries](http://api.npolar.no/indicator/timeseries/?q=) (data)

### Relations

* 1 indicator is the parent of 0..* parameters
* 1 parameter is the parent of 0..* timeseries

An [indicator](https://api.npolar.no/indicator/84809b2b-9545-540a-93d7-a36052174e57) holds child parameters as URIs:
```json
{ "id": "84809b2b-9545-540a-93d7-a36052174e57",
  "collection": "indicator",
  "schema": "http://api.npolar.no/schema/indicator",
  "parameters": [
    "http://api.npolar.no/indicator/parameter/a2e0f851-2657-5223-b365-6aafa900e133",
    "http://api.npolar.no/indicator/parameter/b9b28976-5feb-531e-bb40-80667357d82f"
  ]
}
```

A [parameter](http://api.npolar.no/indicator/parameter/a2e0f851-2657-5223-b365-6aafa900e133) holds child timeseries' as URIs:
```json
{ "id": "a2e0f851-2657-5223-b365-6aafa900e133",
  "collection": "parameter",
  "schema": "http://api.npolar.no/schema/indicator-parameter",
  "timeseries": [
    "http://api.npolar.no/indicator/timeseries/34fc89cd-72de-56ad-81b0-b0b3b0748d1c"
  ]
}

```