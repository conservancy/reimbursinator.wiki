# API Reference

URIs relative to http://reimbursinatorserver/api/v1

## Reports

Method | HTTP request | Description
-------|--------------|------------
[create](reports.create) | POST /**username**/reports | Creates a new report
[delete](reports.delete) | DELETE /**username**/reports/**id** | Deletes an existing report
[get](reports.get) | GET /**username**/reports/**id** | Gets the specified report
[list](reports.list) | GET /**username**/reports | Lists reports created by the user
[update](reports.update) | PUT /**username**/reports/**id** | Updates a report's content

## Sections

Method | HTTP request | Description
-------|--------------|------------
[update](sections.update) | PUT /**username**/reports/**rid**/sections/**sid** | Updates a section's content