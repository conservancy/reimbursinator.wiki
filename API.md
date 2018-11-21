# API Reference

URIs relative to http://reimbursinatorserver/api/v1

## Reports

Method | HTTP request | Description
-------|--------------|------------
[create](reports.create) | POST /**username**/reports | Creates a new report
[delete](reports_delete) | DELETE /**username**/reports/**id** | Deletes an existing report
[get](reports_get) | GET /**username**/reports/**id** | Gets the specified report
[list](reports_list) | GET /**username**/reports | Lists reports created by the user
[update](reports_update) | PUT /**username**/reports/**id** | Updates a report's content

## Sections

Method | HTTP request | Description
-------|--------------|------------
[update](section_update) | PUT /**username**/reports/**rid**/sections/**sid** | Updates a section's content
