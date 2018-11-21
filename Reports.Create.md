* Requires authorization

This creates a new report for the user and returns it as a JSON object.

## Parameters

Parameter name | Value | Description
---------------|-------|------------
username | string | The name of the user to create a report for.

## Request Example

```
POST /username/reports HTTP/1.1
Host: www.reimbursinator.com
Content-Type: application/json
Content-Length: 256
```

```javascript
{
  “title”: "2018 Portland Trip"
}
```

## Response Example

```
HTTP/1.1 200 OK
Content-Type: application/json
```

```javascript
{
  "title": "2018 Portland trip",
  "date_created": "2018-05-22T14:56:28.000Z",
  "submitted": false,
  "date_submitted": "0000-00-00T00:00:00.000Z",
  “sections”: [
    {
      “id”: 1,
      "completed": false,
      “title”: “Flight Info”,
      “html_description”: “<p>Enter flight details here.</p>”,
      “fields”: {
        “international”: {
          “label”: “International flight”,
          “type”: “boolean”
        },
        “travel_date”: {
          “label”: “Travel start date”,
          “type”: “date”,
        },
        “fare”: {
          “label”: “Fare”,
          “type”: “decimal”
        },
        “lowest_fare_screenshot”: {
          “label”: “Lowest fare screenshot”,
          “type”: “file”
        },
        “plane_ticket_invoice”: {
          “label”: “Plane ticket invoice PDF”,
          "type": "file"
        }
      }
      "rule_violations": [
      ]
    },
    {
      “id”: 2,
      "completed": false,
      “title”: “Hotel info”,
      “html_description”: “<p>If you used a hotel, please enter the details.</p>”,
      “fields”: {
        “total”: {
          “label”: “Total cost”,
          "type": "decimal"
        }
      },
      "rule_violations": [
      ]
    }
  ]
}
```