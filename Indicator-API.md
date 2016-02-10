There are 2 indicator APIs:

* [/indicator/parameter](http://api.npolar.no/indicator/parameter/?q=) (Parameter/metadata)
* [/indicator/timeseries](http://api.npolar.no/indicator/timeseries/?q=) (data)

### Relations

* A parameter is the parent of 0..* timeseries

Example [parameter](http://api.npolar.no/indicator/parameter/a2e0f851-2657-5223-b365-6aafa900e133):
```json
{ "id": "a2e0f851-2657-5223-b365-6aafa900e133",
  "timeseries": [
    "http://api.npolar.no/indicator/timeseries/34fc89cd-72de-56ad-81b0-b0b3b0748d1c"
  ]
}

```