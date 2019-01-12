URIs relative to http://reimbursinatorserver/api/v1

## User
Method | HTTP request | Description
-------|--------------|------------
[create](users.create) | POST /**username**/login | Creates a new user account
[login](users.login) | DELETE /**username**/users/**rid** | Logs in the user
[logout](users.logout) | DELETE /**username**/users/**rid** | Logs in the user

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