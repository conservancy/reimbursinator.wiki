* Requires authorization

This deletes a report from a user's account.

## Parameters

Parameter name | Value | Description
---------------|-------|------------
username | string | The name of the user to create a report for
rid | integer | The ID of the report to delete

## Request Example

```
DELETE /myusername/reports/12 HTTP/1.1
```
## Response Example

```
HTTP/1.1 200 OK
```