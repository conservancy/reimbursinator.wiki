* Requires authorization

This retrieves the specified report and all its sections.

## Parameters

Parameter name | Value | Description
---------------|-------|------------
username | string | The name of the user who created the report
rid | integer | The ID of the report to retrieve

## Request Example

```
GET /myusername/reports/2 HTTP/1.1
Host: www.reimbursinator.com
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
      "completed": true,
      “title”: “Flight Info”,
      “html_description”: “<p>Enter flight details here.</p>”,
      “fields”: {
        “international”: {
          “label”: “International flight”,
          “type”: “boolean”,
          "value": true
        },
        “travel_date”: {
          “label”: “Travel start date”,
          “type”: “date”,
          "value": "2016-05-22T14:56:28.000Z"
        },
        “fare”: {
          “label”: “Fare”,
          “type”: “decimal”,
          "value": "1024.99"
        },
        “lowest_fare_screenshot”: {
          “label”: “Lowest fare screenshot”,
          “type”: “file”,
          "value": "e92h842jiu49f8..."
        },
        “plane_ticket_invoice”: {
          “label”: “Plane ticket invoice PDF”,
          "type": "file",
          "value": ""
        }
      }
      "rule_violations": [
        {
          "error_text": "Plane ticket invoice must be submitted."
        }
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