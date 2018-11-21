* Requires authorization

This replaces a section's fields with updated data, and marks the section as "completed".

## Parameters

Parameter name | Value | Description
---------------|-------|------------
username | string | The name of the user to create a report for
rid | integer | The ID of the report containing the section to update
sid | integer | The ID of the section to update

## Request Example

See [[section fields]] for information on the field formats used in this json example.

```
PUT /myusername/reports/12/sections/2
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