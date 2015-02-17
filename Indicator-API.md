### Relations

* 1 indicator is the parent of 0..* parameters
* 1 parameter is the parent of 0..* timeseries

Indicators store their child parameters as URIs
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