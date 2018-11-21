* Requires authorization

This retrieves a list of all reports for the specified user.

## Parameters

Parameter name | Value | Description
---------------|-------|------------
username | string | The name of the user to retrieve reports for

## Request Example

```
GET /myusername/reports HTTP/1.1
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
      "title": "2018 Portland trip",
      "date_created": "2018-05-22T14:56:28.000Z",
      "state": "created",
      "date_submitted": "0000-00-00T00:00:00.000Z"
    },
    {
      "title": "2017 Las Angeles trip",
      "date_created": "2017-05-22T14:56:28.000Z",
      "state": "submitted",
      "date_submitted": "2017-07-22T14:56:28.000Z"
    },
    {
      "title": "2017 Denver trip",
      "date_created": "2015-04-22T14:56:28.000Z",
      "state": "accepted",
      "date_submitted": "2015-06-22T14:56:28.000Z"
    }
  ]
}
```