# APS Design Automation Friendly Docs

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

Design Automation docs for Autodesk Platform Services (APS): 40 step-by-step tutorials and 43 REST endpoint references. The `http-docs/` files follow `http-{resource}-{path}-{METHOD}`.

### Tutorials: AutoCAD (8 files)
End-to-end walkthrough for running AutoCAD automation in the cloud: authenticate, create a nickname, upload an app bundle, publish an activity, prepare cloud storage, post a work item and download results.
- [About this tutorial](how-to-docs/autocad-about_this_tutorial.md)
- [Task 1: Authenticate](how-to-docs/autocad-task1-authenticate.md)
- [Task 3: Upload app bundle](how-to-docs/autocad-task3-upload-appbundle.md)
- [Task 4: Publish activity](how-to-docs/autocad-task4-publish-activity.md)
- [Task 6: Post work item](how-to-docs/autocad-task6-post-workitem.md)
- [Task 7: Download results](how-to-docs/autocad-task7-download-results.md)
- Other files: nickname and cloud storage tasks.

### Tutorials: Inventor (8 files)
Same flow as AutoCAD, applied to Inventor.
- [About this tutorial](how-to-docs/inventor-about-this-tutorial.md)
- [Task 1: Authenticate](how-to-docs/inventor-task1-authenticate.md)
- [Task 3: Upload app bundle](how-to-docs/inventor-task3-upload-appbundle.md)
- [Task 4: Publish activity](how-to-docs/inventor-task4-publish-activity.md)
- [Task 6: Post work item](how-to-docs/inventor-task6-post-workitem.md)
- [Task 7: Download results](how-to-docs/inventor-task7-download-results.md)
- Other files: nickname and cloud storage tasks.

### Tutorials: Revit (9 files)
Revit tutorial. It adds steps to convert an add-in and to create an APS app.
- [About this tutorial](how-to-docs/revit-about_this_tutorial.md)
- [Step 1: Convert add-in](how-to-docs/revit-step1-convert-addin.md)
- [Step 2: Create APS app](how-to-docs/revit-step2-create-forge-app.md)
- [Step 4: Publish app bundle](how-to-docs/revit-step4-publish-appbundle.md)
- [Step 5: Publish activity](how-to-docs/revit-step5-publish-activity.md)
- [Step 7: Post work item](how-to-docs/revit-step7-post-workitem.md)
- [Step 8: Download results](how-to-docs/revit-step8-download-results.md)
- Other files: nickname and cloud storage steps.

### Tutorials: 3ds Max (7 files)
Tutorial for 3ds Max. It covers authentication, nickname, activity creation, cloud storage, work item submission and results download.
- [About this tutorial](how-to-docs/3dsmax-about_tutorial.md)
- [Task 1: Authenticate](how-to-docs/3dsmax-task1-authenticate.md)
- [Task 3: Create activity](how-to-docs/3dsmax-task3-create-activity.md)
- [Task 5: Submit work item](how-to-docs/3dsmax-task5-submit-workitem.md)
- [Task 6: Download results](how-to-docs/3dsmax-task6-download-results.md)
- Other files: nickname and cloud storage tasks.

### Tutorials: Fusion (7 files)
Tutorial for Fusion. It ends with opening the result in Fusion.
- [About this tutorial](how-to-docs/fusion-about-this-tutorial.md)
- [Task 1: Authenticate](how-to-docs/fusion-task1-authenticate.md)
- [Task 3: Upload app bundle](how-to-docs/fusion-task3-upload-appbundle.md)
- [Task 4: Publish activity](how-to-docs/fusion-task4-publish-activity.md)
- [Task 5: Post work item](how-to-docs/fusion-task5-post-workitem.md)
- [Task 6: Open result in Fusion](how-to-docs/fusion-task6-open-result-in-fusion.md)
- Other file: nickname task.

### Tutorials: common
- [Using on-demand inputs](how-to-docs/common-using-on-demand-inputs.md) (1 file): a topic that applies across engines.

### Activities API (13 files)
Create, list, get and delete activities. Also manage activity aliases (list, create, get, update, delete) and activity versions (list, create, get, delete).
- [GET /activities](http-docs/http-activities-GET.md)
- [POST /activities](http-docs/http-activities-POST.md)
- [GET /activities/{id}](http-docs/http-activities-id-GET.md)
- [DELETE /activities/{id}](http-docs/http-activities-id-DELETE.md)
- [GET aliases](http-docs/http-activities-id-aliases-GET.md)
- [POST alias](http-docs/http-activities-id-aliases-POST.md)
- [PATCH alias](http-docs/http-activities-id-aliases-aliasId-PATCH.md)
- [GET versions](http-docs/http-activities-id-versions-GET.md)
- [POST version](http-docs/http-activities-id-versions-POST.md)

### App bundles API (13 files)
Same structure as Activities, applied to app bundles: list, create, get, delete, aliases and versions.
- [GET /appbundles](http-docs/http-appbundles-GET.md)
- [POST /appbundles](http-docs/http-appbundles-POST.md)
- [GET /appbundles/{id}](http-docs/http-appbundles-id-GET.md)
- [DELETE /appbundles/{id}](http-docs/http-appbundles-id-DELETE.md)
- [GET aliases](http-docs/http-appbundles-id-aliases-GET.md)
- [PATCH alias](http-docs/http-appbundles-id-aliases-aliasId-PATCH.md)
- [GET versions](http-docs/http-appbundles-id-versions-GET.md)
- [POST version](http-docs/http-appbundles-id-versions-POST.md)

### Work items API (7 files)
Submit work items singly, in batches or combined. Also get status, delete, and query by start time.
- [POST /workitems](http-docs/http-workitems-POST.md)
- [POST batch](http-docs/http-workitems-batch-POST.md)
- [POST combine](http-docs/http-workitems-combine-POST.md)
- [GET /workitems/{id}](http-docs/http-workitems-id-GET.md)
- [DELETE /workitems/{id}](http-docs/http-workitems-id-DELETE.md)
- [GET workitems after time](http-docs/http-workitems-startAfterTime-GET.md)
- [POST status](http-docs/http-workitems-status-POST.md)

### Engines, health, limits and apps (10 files)
- Engines (2 files): [GET /engines](http-docs/http-engines-GET.md), [GET /engines/{id}](http-docs/http-engines-id-GET.md)
- Health (2 files): [engine health](http-docs/http-health-engine-GET.md), [engine stats](http-docs/http-health-engine-stats-GET.md)
- Service limits (2 files): [GET](http-docs/http-servicelimits-owner-GET.md), [PUT](http-docs/http-servicelimits-owner-PUT.md)
- Forge apps (3 files): [GET](http-docs/http-forgeapps-id-GET.md), [PATCH](http-docs/http-forgeapps-id-PATCH.md), [DELETE](http-docs/http-forgeapps-id-DELETE.md)
- Shares (1 file): [GET /shares](http-docs/http-shares-GET.md)
<!-- GENERATED:CONTENT_SUMMARY:END -->
