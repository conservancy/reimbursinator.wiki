* Requires authorization

This retrieves a list of all reports for the specified user.

## Parameters

None

## Request Example

```
GET /api/v1/reports HTTP/1.1
Host: www.reimbursinator.com
```

## Response Example

```
HTTP/1.1 200 OK
Content-Type: application/json
```

```javascript
{
  "reports": [
    {
      "submitted": false,
      "date_submitted": "2019-02-15T08:00:00Z",
      "title": "Frank's report",
      "date_created": "2019-02-15T08:00:00Z",
      "user_id": 2,
      "report_pk": 27
    },
    {
      "submitted": false,
      "date_submitted": "2019-02-16T08:00:00Z",
      "title": "Another report",
      "date_created": "2019-02-16T08:00:00Z",
      "user_id": 2,
      "report_pk": 28
    }
  ]
}
```