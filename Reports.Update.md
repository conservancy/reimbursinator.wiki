* Requires authorization

This allows a user to submit a completed report for approval.

## Parameters

Parameter name | Value | Description
---------------|-------|------------
username | string | The name of the user who created the report
rid | integer | The ID of the report to submit for approval

## Request Example

```
PUT /myusername/reports/12
Host: www.reimbursinator.com
Content-Type: application/json
Content-Length: 26
```

```javascript
{
  “state": "submitted"
}
```