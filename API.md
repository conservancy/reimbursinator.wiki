# API Reference

URIs relative to http://reimbursinatorserver/api/v1

## Reports

Method | HTTP request | Description
-------|--------------|------------
[create](reports_create) | POST /**username**/reports | Creates a new report
[delete](reports_delete) | DELETE /**username**/reports/**id** | Deletes an existing report
[get](reports_get) | /**username**/reports/**id** | Gets the specified report
[list](reports_list) | /**username**/reports | Lists reports created by the user
[update](reports_update) | /**username**/reports/**id** | Updates a report's content