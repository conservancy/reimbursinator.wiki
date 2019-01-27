URIs relative to http://reimbursinatorserver/api/v1

# API v1

## Accounts
Method | HTTP request | Description
-------|--------------|------------
[create](accounts.create) | POST /api/v1/**account** | Creates a new user account
[login](accounts.login) | POST /api/v1/**account**/login| Logs in the user
[logout](accounts.logout) | DELETE /api/v1/**account**/logout| Logs out the user

** It's not RESTful to add an HTTP request for login/logout
https://stackoverflow.com/questions/7140074/restfully-design-login-or-register-resources

## Reports

Method | HTTP request | Description
-------|--------------|------------
[create](reports.create) | POST /api/v1/report | Creates a new report
[delete](reports.delete) | DELETE /api/v1/report/**rid** | Deletes an existing report
[get](reports.get) | GET /api/v1/report/**rid** | Gets the specified report
[list](reports.list) | GET /api/v1/reports | Lists reports created by the user
[update](reports.update) | PUT /api/v1/report/**rid** | Updates a report's content
Todo: Submit | |

## Sections

Method | HTTP request | Description
-------|--------------|------------
[update](sections.update) | PUT /api/v1/report/**rid**/section/**sid** | Updates a section's content