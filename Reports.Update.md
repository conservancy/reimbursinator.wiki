* Requires authorization

This allows a user to edit or submit a completed report for approval.

## Parameters

Parameter name | Value | Description
---------------|-------|------------
rid | integer | The primary key of the report to edit or submit.

## Request Example

```
PUT /myusername/reports/12
Host: www.reimbursinator.com
Content-Type: application/json
Content-Length: 26
```

```javascript
{
  "title": "My Latest Trip"
  “state": "submitted"
}
```

## Response Example

```
HTTP/1.1 200 OK
Content-Type: application/json
```

```javascript
{
  "message": "Report submitted.",
}
```