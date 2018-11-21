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

To do...