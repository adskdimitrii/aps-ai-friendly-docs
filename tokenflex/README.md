# APS Token Flex Friendly Docs

Documentation for the Token Flex Usage Data API (query and export token consumption data for Token Flex contracts).

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

Documentation for the Token Flex API, which covers contracts, usage queries and data exports. It has 29 files: 6 developer guides, 2 how-to guides and 21 HTTP endpoint references.

### Developer guides (6 files)
Concepts, authentication, error handling and rate limits.
- [Overview](developers-guide-docs/overview.md): what Token Flex is and what the API offers.
- [Basics](developers-guide-docs/basics.md): core concepts and how to get started.
- [Authentication](developers-guide-docs/authentication.md): how to authenticate requests.
- [Error handling](developers-guide-docs/error_handling.md): error responses and how to handle them.
- [Token Flex rate limits](developers-guide-docs/rate-limits-tokenflex-rate-limits.md): limits that apply to Token Flex endpoints.
- [Forge rate limits](developers-guide-docs/rate-limits-forge-rate-limits.md): limits that apply to the underlying platform.

### How-to guides (2 files)
Tutorials for the two main workflows.
- [Query usage data](how-to-docs/query.md): run usage queries and retrieve the results.
- [Export data](how-to-docs/export.md): create and manage data exports.

### Contracts and enrichment (5 endpoints)
Read-only `GET` endpoints for contract details, fields and enrichment categories.
- [GET /contract](http-docs/http-contract-GET.md): list contracts.
- [GET /contract/{contract_number}](http-docs/http-contract-contract_number-GET.md): get one contract.
- [GET contract fields](http-docs/http-contract-contract_number-field-GET.md): list the fields available for a contract.
- [GET contract enrichment](http-docs/http-contract-contract_number-enrichment-GET.md): list enrichment data for a contract.
- [GET enrichment by category](http-docs/http-contract-contract_number-enrichment-enrichment_category-GET.md): get enrichment data for one category.

### Usage queries (4 endpoints)
Query token consumption for a contract.
- [POST usage query](http-docs/http-usage-contract_number-query-POST.md): submit a usage query.
- [GET usage query result](http-docs/http-usage-contract_number-query-query_id-GET.md): fetch the results of a submitted query by ID.
- [GET usage summary](http-docs/http-usage-contract_number-summary-GET.md): get summarized usage.
- [GET last usage](http-docs/http-usage-contract_number-last-GET.md): get the most recent usage data.

### Export requests (7 endpoints)
Create and manage on-demand export jobs.
- [POST create export request](http-docs/http-export-contract_number-requests-POST.md): start a new export.
- [GET list export requests](http-docs/http-export-contract_number-requests-GET.md): list export requests for a contract.
- [GET export request](http-docs/http-export-contract_number-requests-request_key-GET.md): check the status of one export request.
- [DELETE export request](http-docs/http-export-contract_number-requests-request_key-DELETE.md): delete an export request.
- [POST refresh URL](http-docs/http-export-contract_number-requests-request_key-refreshUrl-POST.md): refresh an expired download URL.
- [POST retry](http-docs/http-export-contract_number-requests-request_key-retry-POST.md): retry a failed export.
- [POST mark read](http-docs/http-export-contract_number-requests.markRead-POST.md): mark export requests as read.

### Scheduled exports (5 endpoints)
Create and manage recurring exports.
- [POST create schedule](http-docs/http-export-contract_number-schedules-POST.md): create an export schedule.
- [GET list schedules](http-docs/http-export-contract_number-schedules-GET.md): list export schedules.
- [GET schedule](http-docs/http-export-contract_number-schedules-schedule_id-GET.md): get one schedule.
- [PUT update schedule](http-docs/http-export-contract_number-schedules-schedule_id-PUT.md): update a schedule.
- [DELETE schedule](http-docs/http-export-contract_number-schedules-schedule_id-DELETE.md): delete a schedule.
<!-- GENERATED:CONTENT_SUMMARY:END -->

## Source

Autodesk APS Token Flex docs:
- https://aps.autodesk.com/en/docs/tokenflex/v1/developers_guide/overview/
- https://aps.autodesk.com/en/docs/tokenflex/v1/tutorials/query/
- https://aps.autodesk.com/en/docs/tokenflex/v1/reference/http/
