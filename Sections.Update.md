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
  “fields”: [
    “international”: true,
    “travel_date”: "2012-04-23T18:25:43.511Z",
    “fare”: "1024.99",
    "lowest_fare_screenshot": "somepicture.jpg"
  ]
  "rule_violations": [
    {
      "label": "Airline fare pre-approval check",
      "rule_break_text": "Fares cannot be more than $500.",
    },
    {
      "label": "Travel date check",
      "rule_break_text": "You need administrator approval to reserve a flight whose departure date is less than 30 days away."
    }
  ]
}
```