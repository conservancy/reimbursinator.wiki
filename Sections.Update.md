* Requires authorization

This replaces a section's fields with updated data, and marks the section as "completed".

## Parameters

Parameter name | Value | Description
---------------|-------|------------
rid | integer | The primary key of the report containing the section to update
sid | integer | The primary key of the section to update

## Request Example

See [[section fields]] for information on the field formats used in this json example.

```
PUT /api/v1/report/12/section/2
Host: www.reimbursinator.com
Content-Type: application/json
Content-Length: 256
```

```javascript
{
  “fields”: [
    “international”: true,
    “travel_date”: "2012-04-23T18:25:43.511Z",
    “fare”: "1024.99"
    "lowest_fare_screenshot": "4jFuIGlzIGRpc3Rpbmd1aXNoZWQsIG5vdCBvbmx5IGJ5IGhpcyByZWFzb24sIGJ1dCBieSB0aGlzIHNpbmd1bGFyIHBhc3Npb24gZ..."
  ]
}
```

## Response Example

```
HTTP/1.1 200 OK
Content-Type: application/json
```

```javascript
{
    "html_description":"<p>Enter flight details here.</p>",
    "title":"Flight Info",
    "completed":true,
    "fields":[
        {
            "label":"Is this an international flight?",
            "number":0,
            "field_name":"international",
            "id":134,
            "completed":true,
            "value":true,
            "field_type":"boolean"
        },
        {
            "label":"Departure date",
            "number":1,
            "field_name":"departure_date",
            "id":131,
            "completed":true,
            "value":"2019-01-04",
            "field_type":"date"
        },
        {
            "label":"Return date",
            "number":2,
            "field_name":"return_date",
            "id":135,
            "completed":true,
            "value":"2019-01-07",
            "field_type":"date"
        },
        {
            "label":"Fare",
            "number":3,
            "field_name":"fare",
            "id":133,
            "completed":true,
            "value":"350.00",
            "field_type":"decimal"
        },
        {
            "label":"Transit wait",
            "number":4,
            "field_name":"layovers",
            "id":132,
            "completed":true,
            "value":1,
            "field_type":"integer"
        },
        {
            "label":"Screenshot of fare search",
            "number":5,
            "field_name":"fare_search_screenshot",
            "id":130,
            "completed":true,
            "value":"47683622_10155761007843414_2520540912442933248_o.jpg",
            "field_type":"file"
        }
    ],
    "id":61
}
```