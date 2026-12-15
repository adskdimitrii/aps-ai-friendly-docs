# APS ACC Data Connector Schema Docs

Schema reference documentation for the [ACC Data Connector API](https://developer.api.autodesk.com/data-connector/v1/doc).

The Data Connector provides bulk data extraction for ACC projects. This folder documents the **data schemas** (column definitions and field types) for each extractable service group.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The `acc-dataconnector` domain contains 52 schema docs describing the tables exposed by the Autodesk Construction Cloud (ACC) Data Connector. Every file lives in `schema-docs/`. Start with the [schema index](schema-docs/_index.md), which lists all available schemas.

### Activities

About 10 files cover the activity log, which records user actions across ACC modules. The main [activities](schema-docs/activities.md) doc describes the table. Nine companion docs give column details for each activity verb, grouped by module:
- [Admin verbs](schema-docs/activities_admin_verb_column_details.md)
- [Assets verbs](schema-docs/activities_assets_verb_column_details.md)
- [Bridge verbs](schema-docs/activities_bridge_verb_column_details.md)
- [Cost verbs](schema-docs/activities_cost_verb_column_details.md)
- [Docs verbs](schema-docs/activities_docs_verb_column_details.md)
- [Issues verbs](schema-docs/activities_issues_verb_column_details.md)
- [RFIs verbs](schema-docs/activities_rfis_verb_column_details.md)
- [Sheets verbs](schema-docs/activities_sheets_verb_column_details.md)
- [Submittals verbs](schema-docs/activities_submittals_verb_column_details.md)

### Admin and project setup

About 3 files cover accounts, projects, users, companies and roles.
- [admin](schema-docs/admin.md): the core admin schema.
- [cdcadmin](schema-docs/cdcadmin.md): the change data capture (CDC) variant.
- [cdcv2admin](schema-docs/cdcv2admin.md): the CDC v2 variant.

### Cost management and estimating

About 4 files cover budgets, contracts, change orders, cost items, estimates and quantity takeoff.
- [cost](schema-docs/cost.md)
- [cdccost](schema-docs/cdccost.md)
- [estimates](schema-docs/estimates.md)
- [takeoff](schema-docs/takeoff.md)

### Issues and RFIs

About 5 files cover issue tracking and requests for information.
- [issues](schema-docs/issues.md)
- [issuesbim360](schema-docs/issuesbim360.md): legacy BIM 360 issues.
- [cdcissues](schema-docs/cdcissues.md)
- [rfis](schema-docs/rfis.md)
- [cdcrfis](schema-docs/cdcrfis.md)

### Submittals, reviews and transmittals

About 7 files cover submittal workflows, review processes, transmittals and packages.
- [submittals](schema-docs/submittals.md)
- [submittalsacc](schema-docs/submittalsacc.md)
- [cdcsubmittalsacc](schema-docs/cdcsubmittalsacc.md)
- [reviews](schema-docs/reviews.md)
- [transmittals](schema-docs/transmittals.md)
- [cdctransmittals](schema-docs/cdctransmittals.md)
- [packages](schema-docs/packages.md)

### Sheets, markups and photos

About 6 files cover drawing sheets, markups and project photos.
- [sheets](schema-docs/sheets.md)
- [cdcsheets](schema-docs/cdcsheets.md)
- [markups](schema-docs/markups.md)
- [cdcmarkups](schema-docs/cdcmarkups.md)
- [photos](schema-docs/photos.md)
- [clashes](schema-docs/clashes.md)

### Assets, locations and classifications

About 4 files cover asset tracking, location breakdown structures and classification systems.
- [assets](schema-docs/assets.md)
- [locations](schema-docs/locations.md)
- [cdclocations](schema-docs/cdclocations.md)
- [classifications](schema-docs/classifications.md)

### Field, quality and meetings

About 6 files cover forms, checklists, daily logs and meeting minutes.
- [forms](schema-docs/forms.md)
- [checklists](schema-docs/checklists.md)
- [dailylogs](schema-docs/dailylogs.md)
- [meetingminutes](schema-docs/meetingminutes.md)
- [cdcmeetingminutes](schema-docs/cdcmeetingminutes.md)
- [changes](schema-docs/changes.md)

### Schedule, relationships and insights

About 7 files cover project schedules, cross-entity relationships and Insight (IQ) data.
- [schedule](schema-docs/schedule.md)
- [cdcschedule](schema-docs/cdcschedule.md)
- [relationships](schema-docs/relationships.md)
- [cdcrelationships](schema-docs/cdcrelationships.md)
- [iq](schema-docs/iq.md)
- [cdciq](schema-docs/cdciq.md)

### Naming conventions

- Files prefixed `cdc` are the change data capture variants of a schema. They cover incremental changes rather than full snapshots.
- Files without the prefix are the standard full-extract schemas.
- Files ending in `_verb_column_details` list the columns that apply to specific activity verbs.
<!-- GENERATED:CONTENT_SUMMARY:END -->
