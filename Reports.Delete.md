* Requires authorization

This deletes a report from a user's account.

## Parameters

Parameter name | Value | Description
---------------|-------|------------
rid | integer | The primary key of the report to delete

## Request Example

```
DELETE /api/v1/report/12 HTTP/1.1
```
## Response Example

```
HTTP/1.1 200 OK
Content-Type: application/json
```

```javascript
{
  "message": "Report deleted.",
}
```