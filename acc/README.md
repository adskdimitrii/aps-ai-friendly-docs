# APS ACC Friendly Docs

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The `acc` domain covers Autodesk Construction Cloud APIs. It has 481 files in two subdirectories: `how-to-docs/` (70 tutorials) and `http-docs/` (411 endpoint references). There are no `developers-guide-docs/` or `reference-docs/` folders. Filenames start with the service name, so you can find docs by prefix.

### Admin, projects, users and companies (~45 files)
- Project and user admin: [List projects](http-docs/http-admin-accounts-accountidprojects-GET.md), [Create project](http-docs/http-admin-accounts-accountidprojects-POST.md), [Get project](http-docs/http-admin-projectsprojectId-GET.md), [Add project user](http-docs/http-admin-projects-project-Id-users-POST.md), [Import project users](http-docs/http-admin-v2-projects-project-Id-users-import-POST.md).
- Project lifecycle (archive, restore, unarchive, mark for deletion, list transitions): [Archive project](http-docs/http-admin-projectsprojectId-lifecycle-archive-POST.md).
- User-centric lookups: [User projects](http-docs/http-admin-usersuseridprojects-GET.md), [User roles](http-docs/http-admin-usersuseridroles-GET.md), [User products](http-docs/http-admin-usersuseridproducts-GET.md).
- Account users (`http-users-*`, 7 files): [List users](http-docs/http-users-GET.md), [Search users](http-docs/http-users-search-GET.md).
- Companies (`http-companies-*`, `http-projects--project_id-*`, 10 files): [List companies](http-docs/http-companies-GET.md), [Import companies](http-docs/http-companies-import-POST.md).
- Business units: [GET](http-docs/http-business_units_structure-GET.md), [PUT](http-docs/http-business_units_structure-PUT.md).
- How-tos: [Create and configure projects](how-to-docs/admin-admin-create-configure-projects.md), [Delete projects](how-to-docs/admin-admin-delete-projects.md), [Manage access to ACC](how-to-docs/getting-started-manage-access-to-acc.md), [Retrieve account and project IDs](how-to-docs/getting-started-retrieve-account-and-project-id.md).

### Cost management (~130 files)
The largest area, with budgets, contracts, change orders, cost items, expenses, payments, time sheets, performance tracking, schedule of values, segments, templates and more.
- Budgets (~9): [List budgets](http-docs/http-cost-budgets-GET.md), [Import budgets](http-docs/http-cost-budgetsimport-POST.md), [Link contracts](http-docs/http-cost-budgets-contractslink-POST.md).
- Contracts and main contracts (~20): [List contracts](http-docs/http-cost-contracts-GET.md), [List main contracts](http-docs/http-cost-main-contracts-GET.md).
- Change orders (~6): [List change orders](http-docs/http-cost-change-orders-GET.md).
- Cost items and sub-items (~14): [List cost items](http-docs/http-cost-cost-items-GET.md), [Batch create cost items](http-docs/http-cost-cost-itemsbatch-create-POST.md).
- Expenses (~10): [List expenses](http-docs/http-cost-expenses-GET.md).
- Time sheets and payments (~8): [List time sheets](http-docs/http-cost-time-sheets-GET.md), [List payments](http-docs/http-cost-payments-GET.md).
- Performance tracking (~14): [Tracking items](http-docs/http-cost-performance-tracking-items-GET.md), [Item instances](http-docs/http-cost-performance-tracking-item-instances-GET.md).
- Schedule of values, segments, templates, values, properties, taxes, attachments, documents, actions and histories (~45): [Schedule of values](http-docs/http-cost-schedule-of-values-GET.md), [Cost values](http-docs/http-cost-values-GET.md), [Attachments](http-docs/http-cost-attachments-GET.md), [Action histories](http-docs/http-cost-action-histories-GET.md).
- How-tos (14): [Set up a budget code template](how-to-docs/cost-cost-setup-budget-code-template.md), [Create a PCO](how-to-docs/cost-create-pco.md), [Track aggregated budget performance](how-to-docs/cost-cost-track-aggregated-budget-performance.md), [Integrate with an external system](how-to-docs/cost-integrate-with-external-system.md), [Link budgets and contracts](how-to-docs/cost-link-budgets-and-contract-new.md), [Attach a cost file (S3)](how-to-docs/cost-attach-cost-file-s3.md).

### Assets and custom attributes (~35 files)
- Assets v2 (batch create, get, patch and delete), categories, statuses, status step sets, custom attributes and error codes (~29 HTTP files): [List assets](http-docs/http-assets-assets-v2-GET.md), [Batch create assets](http-docs/http-assets-assets-batch-create-POST-v2.md), [List categories](http-docs/http-assets-categories-GET.md), [List asset statuses](http-docs/http-assets-asset-statuses-GET.md).
- Cross-product custom attributes: [Definitions](http-docs/http-customattributes-custom-attribute-definitions-GET.md), [Items](http-docs/http-customattributes-items-GET.md).
- How-tos: [Create assets project settings](how-to-docs/assets-create-assets-project-settings.md), [Manage assets](how-to-docs/assets-manage-assets.md), [Retrieve assets data](how-to-docs/assets-retrieve-assets-data.md).

### Files, document management and sheets (~60 files)
- Document management (`http-document-management-*`, 9): [Folder permissions](http-docs/http-document-management-projects-project_id-folders-folder_id-permissions-GET.md), [Custom attribute definitions](http-docs/http-document-management-custom-attribute-definitions-GET.md), [Naming standards](http-docs/http-document-management-naming-standards-id-GET.md).
- Files export, RCM linked files, packages, photos and transmittals (~13): [Export PDF files](http-docs/http-v1-files-export-pdf-files-POST.md), [Linked files](http-docs/http-rcm-linked-files-GET.md), [List packages](http-docs/http-packages-list-packages-GET.md), [Get photo](http-docs/http-photos-getphoto-GET.md), [List transmittals](http-docs/http-transmittals-listtransmittals-GET.md).
- Sheets (`http-sheets-*`, ~25): uploads, exports, version sets, collections, review sheets, thumbnails and batch operations. [List sheets](http-docs/http-sheets-sheets-GET.md), [Create upload](http-docs/http-sheets-uploads-POST.md), [Create export](http-docs/http-sheets-exports-POST.md).
- How-tos: [Upload document (S3)](how-to-docs/files-upload-document-s3.md), [Download document (S3)](how-to-docs/files-download-document-s3.md), [Export PDF files](how-to-docs/files-export-pdf-files.md), [RCM linked files](how-to-docs/files-rcm-linked-files.md), [Export sheets](how-to-docs/sheets-export-sheets.md), [Upload sheets](how-to-docs/sheets-upload-sheets.md).

### Issues, RFIs and submittals (~85 files)
- Issues (`http-issues-*`, ~17): [List issues](http-docs/http-issues-issues-GET.md), [Create issue](http-docs/http-issues-issues-POST.md), [Comments](http-docs/http-issues-comments-GET.md), [Issue types](http-docs/http-issues-issue-types-GET.md), [Pins](http-docs/http-issues-pinsbatch-get-POST.md).
- RFIs (`http-rfis-*`, ~17): [Create RFI](http-docs/http-rfis-rfis-POST.md), [Search RFIs](http-docs/http-rfis-rfi-search-POST.md), [Add response](http-docs/http-rfis-rfis-id-responses-POST.md), [Workflow](http-docs/http-rfis-workflow-GET.md).
- Submittals (`http-submittals-*`, ~37): items, packages, specs, steps, tasks, templates, responses, mappings and custom identifiers. [List items](http-docs/http-submittals-items-GET.md), [Transition item](http-docs/http-submittals-items-itemIdtransition-POST.md), [List packages](http-docs/http-submittals-packages-GET.md).
- How-tos: Issues (9): [Create issues](how-to-docs/issues-create-issues.md), [Retrieve issues](how-to-docs/issues-retrieve-issues.md), [Upload issue attachments](how-to-docs/issues-upload-issue-attachments.md). RFIs (5): [Create an RFI](how-to-docs/rfis3-rfi-create.md), [RFI transitions](how-to-docs/rfis3-rfi-transitions.md). Submittals (6): [Create a submittal item](how-to-docs/submittals-create-submittal-item.md), [Submittal transitions](how-to-docs/submittals-submittal-transitions.rst.md).

### Forms, reviews and locations (~50 files)
- Forms (`http-forms-*`, 13): [List forms (v2)](http-docs/http-forms-forms-v2-GET.md), [Create form](http-docs/http-forms-forms-POST.md), [Form templates](http-docs/http-forms-form-templates-GET.md), [Batch update values (v2)](http-docs/http-forms-valuesbatch-update-v2-PUT.md).
- Reviews (`http-reviews-*`, 16): [Create review](http-docs/http-reviews-createreview-POST.md), [Create workflow](http-docs/http-reviews-createworkflow-POST.md), [Workflow drafts](http-docs/http-reviews-workflowdrafts-GET.md).
- Locations (4): [List nodes](http-docs/http-locations-nodes-GET.md).
- How-tos: [Create and update forms](how-to-docs/forms-create-update-forms.md), [Retrieve forms v2](how-to-docs/forms-retrieve-forms-v2.md), [Manage layouts and tables](how-to-docs/forms-manage-layouts-and-tables.md), [Create a review](how-to-docs/reviews-reviews-create-review.md), [Create a workflow](how-to-docs/reviews-reviews-create-workflow.md), [Configure locations tree](how-to-docs/locations-configure-locations-tree.md).

### Model coordination, model properties and relationships (~60 files)
- Clash service v3 (`http-mc-clash-service-v3-*`, 18): [Get clash test](http-docs/http-mc-clash-service-v3-get-clash-test-GET.md), [Grouped clashes](http-docs/http-mc-clash-service-v3-get-grouped-clashes-GET.md).
- Model set service v3 (`http-mc-modelset-service-v3-*`, 26): [Create model set](http-docs/http-mc-modelset-service-v3-create-model-set-POST.md), [Get model sets](http-docs/http-mc-modelset-service-v3-get-model-sets-GET.md), [Model set views](http-docs/http-mc-modelset-service-v3-get-model-set-views-GET.md).
- Model properties index and diff v2 (`http-index-v2-*`, 16): [Index query](http-docs/http-index-v2-index-query-post.md), [Diff query](http-docs/http-index-v2-diff-query-post.md), [Index fields](http-docs/http-index-v2-index-fields-get.md).
- Relationship service v2 (9): [Add relationships](http-docs/http-relationship-service-v2-add-relationships-PUT.md), [Search relationships](http-docs/http-relationship-service-v2-search-relationships-GET.md).
- How-tos: [Clash tutorial](how-to-docs/model-coordination-mc-tutorial-clash.md), [Model set tutorial](how-to-docs/model-coordination-mc-tutorial-model-set.md), [Model properties query](how-to-docs/model-properties-query.md), [Model properties diff](how-to-docs/model-properties-diff.md), [Relationships tutorial](how-to-docs/relationships-relationships-tutorial.md).

### Takeoff, classifications and autospecs (~35 files)
- Takeoff (`http-takeoff-*`, 19): packages, takeoff items and types, classification systems, content views, assigned structures and settings. [List packages](http-docs/http-takeoff-projects-project_id-packages-GET.md), [Classification systems](http-docs/http-takeoff-projects-project_id-classification-systems-GET.md), [Settings](http-docs/http-takeoff-projects-project_id-settings-GET.md).
- Classifications (`http-classifications-*`, 6): [List trees](http-docs/http-classifications-trees-GET.md), [Import tree](http-docs/http-classifications-treesimport-POST.md).
- Autospecs (4): [Smart register](http-docs/http-autospecs-getversionsmartregister-GET.md), [Requirements](http-docs/http-autospecs-getversionrequirements-GET.md).
- How-tos: [Extract takeoff inventory](how-to-docs/takeoff-takeoff-extract-inventory.md), [Delete classification node](how-to-docs/classifications-delete-node.md), [Restore classification node](how-to-docs/classifications-restore-node.md), [Retrieve smart register](how-to-docs/autospecs-retrieve-smart-register.md).

### Data connector (~14 files)
- Requests and jobs (11 HTTP files): [Create request](http-docs/http-data-connector-requests-POST.md), [List jobs](http-docs/http-data-connector-jobs-GET.md), [Job data listing](http-docs/http-data-connector-jobs-jobId-data-listing-GET.md).
- Tutorials (3): [Submit a data request](how-to-docs/data-connector-dc-tutorial-submit-data-request.md), [Find and update a data request](how-to-docs/data-connector-dc-tutorial-find-update-data-request.md), [Retrieve a data extract](how-to-docs/data-connector-dc-tutorial-retrieve-data-extract.md).
<!-- GENERATED:CONTENT_SUMMARY:END -->
