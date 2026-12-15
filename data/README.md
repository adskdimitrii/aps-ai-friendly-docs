# APS Data Friendly Docs

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The **data** domain covers the APS Data Management API: OSS (Object Storage Service) buckets and objects, hubs/projects/folders/items/versions navigation, relationships, downloads, and model publishing. It contains 73 files: 6 how-to guides and 67 HTTP endpoint references.

### How-to guides (6 files)
Step-by-step tutorials for common storage and file workflows.
- [Create an app-managed bucket](how-to-docs/app-managed-bucket.md)
- [Upload a file](how-to-docs/upload-file.md)
- [Download a file](how-to-docs/download-file.md)
- [Create an attachment](how-to-docs/create-attachment.md)
- [Delete and restore a file](how-to-docs/delete-and-restore-file.md)
- [Publish a model](how-to-docs/publish-model.md)

### OSS buckets (~5 files)
Create, list, inspect, delete, and transfer ownership of buckets.
- [GET /buckets](http-docs/http-buckets-GET.md)
- [POST /buckets](http-docs/http-buckets-POST.md)
- [GET bucket details](http-docs/http-buckets--bucketKey-details-GET.md)
- [DELETE bucket](http-docs/http-buckets--bucketKey-DELETE.md)
- [POST transfer bucket ownership](http-docs/http-transferbucketownership-POST.md)
- [POST OSS v2 bucket (pr)](http-docs/http-post-oss-v2-buckets-bucketkey-pr-POST.md)

### OSS objects (~7 files)
Manage objects within a bucket: list, details, copy, delete.
- [GET objects](http-docs/http-buckets--bucketKey-objects-GET.md)
- [GET object details](http-docs/http-buckets--bucketKey-objects--objectKey-details-GET.md)
- [PUT copy object](http-docs/http-buckets--bucketKey-objects--objectKey-copyto--newObjectKey-PUT.md)
- [DELETE object](http-docs/http-buckets--bucketKey-objects--objectKey-DELETE.md)
- [POST signed resource for object](http-docs/http-buckets--bucketKey-objects--objectKey-signed-POST.md)

### Signed S3 upload and download (~9 files)
Direct-to-S3 transfers, including batch operations and resumable uploads.
- [GET signed S3 upload](http-docs/http-buckets--bucketKey-objects--objectKey-signeds3upload-GET.md)
- [POST complete signed S3 upload](http-docs/http-buckets--bucketKey-objects--objectKey-signeds3upload-POST.md)
- [GET signed S3 download](http-docs/http-buckets--bucketKey-objects--objectKey-signeds3download-GET.md)
- [POST batch signed S3 upload](http-docs/http-buckets--bucketKey-objects-batchsigneds3upload-POST.md)
- [POST batch complete upload](http-docs/http-buckets--bucketKey-objects-batchcompleteupload-POST.md)
- [POST batch signed S3 download](http-docs/http-buckets--bucketKey-objects-batchsigneds3download-POST.md)

### Signed resources (4 files)
Fetch, replace, delete, or resume uploads via signed resource IDs.
- [GET signed resource](http-docs/http-signedresources--id-GET.md)
- [PUT signed resource](http-docs/http-signedresources--id-PUT.md)
- [PUT resumable upload](http-docs/http-signedresources--id-resumable-PUT.md)
- [DELETE signed resource](http-docs/http-signedresources--id-DELETE.md)

### Hubs and projects (~6 files)
Entry points for navigating a user's data hierarchy.
- [GET hubs](http-docs/http-hubs-GET.md)
- [GET hub](http-docs/http-hubs-hub_id-GET.md)
- [GET projects](http-docs/http-hubs-hub_id-projects-GET.md)
- [GET project](http-docs/http-hubs-hub_id-projects-project_id-GET.md)
- [GET project hub](http-docs/http-hubs-hub_id-projects-project_id-hub-GET.md)
- [GET top folders](http-docs/http-hubs-hub_id-projects-project_id-topFolders-GET.md)

### Folders (~9 files)
Create, update, browse, and search folders, and read their parent and refs.
- [POST folder](http-docs/http-projects-project_id-folders-POST.md)
- [GET folder](http-docs/http-projects-project_id-folders-folder_id-GET.md)
- [PATCH folder](http-docs/http-projects-project_id-folders-folder_id-PATCH.md)
- [GET folder contents](http-docs/http-projects-project_id-folders-folder_id-contents-GET.md)
- [GET folder search](http-docs/http-projects-project_id-folders-folder_id-search-GET.md)
- [GET folder parent](http-docs/http-projects-project_id-folders-folder_id-parent-GET.md)
- [GET folder refs](http-docs/http-projects-project_id-folders-folder_id-refs-GET.md)

### Items (~9 files)
Create and update items (files), and read their parent, tip version, and version history.
- [POST item](http-docs/http-projects-project_id-items-POST.md)
- [GET item](http-docs/http-projects-project_id-items-item_id-GET.md)
- [PATCH item](http-docs/http-projects-project_id-items-item_id-PATCH.md)
- [GET item tip version](http-docs/http-projects-project_id-items-item_id-tip-GET.md)
- [GET item versions](http-docs/http-projects-project_id-items-item_id-versions-GET.md)
- [GET item parent](http-docs/http-projects-project_id-items-item_id-parent-GET.md)
- [GET item refs](http-docs/http-projects-project_id-items-item_id-refs-GET.md)

### Versions (~8 files)
Create and update versions, and get their item and download formats.
- [POST version](http-docs/http-projects-project_id-versions-POST.md)
- [GET version](http-docs/http-projects-project_id-versions-version_id-GET.md)
- [PATCH version](http-docs/http-projects-project_id-versions-version_id-PATCH.md)
- [GET version item](http-docs/http-projects-project_id-versions-version_id-item-GET.md)
- [GET version download formats](http-docs/http-projects-project_id-versions-version_id-downloadFormats-GET.md)
- [GET version downloads](http-docs/http-projects-project_id-versions-version_id-downloads-GET.md)
- [GET version refs](http-docs/http-projects-project_id-versions-version_id-refs-GET.md)

### Relationships: links and refs (~9 files)
Read relationship links and refs for folders, items, and versions, and create ref relationships with POST.
- [GET folder relationship links](http-docs/http-projects-project_id-folders-folder_id-relationships-links-GET.md)
- [GET folder relationship refs](http-docs/http-projects-project_id-folders-folder_id-relationships-refs-GET.md)
- [POST folder relationship refs](http-docs/http-projects-project_id-folders-folder_id-relationships-refs-POST.md)
- [POST item relationship refs](http-docs/http-projects-project_id-items-item_id-relationships-refs-POST.md)
- [POST version relationship refs](http-docs/http-projects-project_id-versions-version_id-relationships-refs-POST.md)

### Storage, downloads and jobs (~4 files)
Create storage locations, request downloads, and poll job status.
- [POST storage](http-docs/http-projects-project_id-storage-POST.md)
- [POST downloads](http-docs/http-projects-project_id-downloads-POST.md)
- [GET download](http-docs/http-projects-project_id-downloads-download_id-GET.md)
- [GET job](http-docs/http-projects-project_id-jobs-job_id-GET.md)

### Publishing and permissions (~6 files)
Publish models (with or without links), check publish job status, and check permissions. Also includes list operations for items and refs.
- [PublishModel](http-docs/http-PublishModel.md)
- [PublishWithoutLinks](http-docs/http-PublishWithoutLinks.md)
- [GetPublishModelJob](http-docs/http-GetPublishModelJob.md)
- [CheckPermission](http-docs/http-CheckPermission.md)
- [ListItems](http-docs/http-ListItems.md)
- [ListRefs](http-docs/http-ListRefs.md)
<!-- GENERATED:CONTENT_SUMMARY:END -->
