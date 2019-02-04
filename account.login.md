* Requires authorization

This logs a user into their account, returning an authentication token and CSRF token (as a cookie).

## Parameters

None

## Request Example

```
POST /api/v1/account/login/ HTTP/1.1
Host: www.reimbursinator.com
Content-Type: x-www-urlencoded
Content-Length: 256
```

```
username: frank
password: frank12345
```

## Response Example

```
HTTP/1.1 200 OK
Content-Type: application/json
```

```javascript
{
  "key": "df1fjf91ijf09kknafniwlkpaoiehq"
}
```