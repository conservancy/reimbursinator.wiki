URIs relative to http://reimbursinatorserver/api/v1

## User
Method | HTTP request | Description
-------|--------------|------------
[create](users.create) | POST /**username**/login | Creates a new user account
[login](users.login) | GET /**username**/users/**rid** | Logs in the user
[logout](users.logout) | PUT /**username**/users/**rid** | Logs out the user

** It's not RESTful to add an HTTP request for login/logout

## Reports

Method | HTTP request | Description
-------|--------------|------------
[create](reports.create) | POST /**username**/reports | Creates a new report
[delete](reports.delete) | DELETE /**username**/reports/**rid** | Deletes an existing report
[get](reports.get) | GET /**username**/reports/**rid** | Gets the specified report
[list](reports.list) | GET /**username**/reports | Lists reports created by the user
[update](reports.update) | PUT /**username**/reports/**rid** | Updates a report's content
Todo: Submit | |

## Sections

Method | HTTP request | Description
-------|--------------|------------
[update](sections.update) | PUT /**username**/reports/**rid**/sections/**sid** | Updates a section's content