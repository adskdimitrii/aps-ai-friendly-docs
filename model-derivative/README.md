# APS Model Derivative Friendly Docs

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The model-derivative domain has 49 Markdown files. It covers translating source design files into viewable or downloadable formats, and it covers extracting metadata, properties and geometry. The domain has two subdirectories: `http-docs/` (13 API reference pages) and `how-to-docs/` (36 step-by-step tutorials).

### Translation jobs and supported formats (HTTP reference, 2 files)
Start a translation job and check which formats the service supports.
- [POST /job](http-docs/http-job-POST.md): Submit a translation job for a source file (SVF/SVF2 for viewing, STL, OBJ and other outputs).
- [GET /formats](http-docs/http-formats-GET.md): List the supported input and output formats.

### Manifest and derivatives (HTTP reference, 6 files)
Check translation status, then retrieve or delete the derivatives that translation produced.
- [GET /{urn}/manifest](http-docs/http-urn-manifest-GET.md): Get the manifest, which lists derivatives and translation status.
- [DELETE /{urn}/manifest](http-docs/http-urn-manifest-DELETE.md): Delete the manifest and its derivatives.
- [GET derivative download](http-docs/http-urn-manifest-derivativeurn-GET.md): Download a derivative.
- [HEAD derivative](http-docs/http-urn-manifest-derivativeurn-HEAD.md): Check a derivative's headers without downloading it.
- [GET signed cookies](http-docs/http-urn-manifest-derivativeUrn-signedcookies-GET.md): Get signed cookies for accessing derivatives, such as streaming to the viewer.
- [GET thumbnail](http-docs/http-urn-thumbnail-GET.md): Get a thumbnail of the translated model.

### Metadata and properties (HTTP reference, 4 files)
Read model views and object properties from a translated model.
- [GET /{urn}/metadata](http-docs/http-urn-metadata-GET.md): List the model views (GUIDs) in the model.
- [GET /metadata/{guid}](http-docs/http-urn-metadata-guid-GET.md): Get the object tree for a model view.
- [GET /metadata/{guid}/properties](http-docs/http-urn-metadata-guid-properties-GET.md): Get properties for all objects in a view.
- [POST /metadata/{guid}/properties:query](http-docs/http-urn-metadata-guid-properties-query-POST.md): Query properties with filters and pagination.

### References (HTTP reference, 1 file)
- [POST /{urn}/references](http-docs/http-urn-references-POST.md): Set references between a parent file and its external references (xrefs).

### Tutorial: prepare a file for the Viewer (10 files)
These tutorials show how to authenticate, upload a source file to OSS, translate it and display the model in the Viewer. There is one about page and four task pages for each tutorial.
- General files, 5 files: [About](how-to-docs/prep-file4viewer-about-this-tutorial.md), [Authenticate](how-to-docs/prep-file4viewer-task1-authenticate.md), [Upload to OSS](how-to-docs/prep-file4viewer-task2-upload_source_file_to_oss.md), [Translate](how-to-docs/prep-file4viewer-task3-translate-source-file.md), [Display model](how-to-docs/prep-file4viewer-task4-display_model.md).
- Revit room and space info, 5 files: [About](how-to-docs/prep-roominfo4viewer-about-this-tutorial.md), [Translate](how-to-docs/prep-roominfo4viewer-task3-translate-source-file.md), [Display model](how-to-docs/prep-roominfo4viewer-task4-display_model.md). The authenticate and upload pages are also included.

### Tutorial: translate and download other formats (15 files)
Each tutorial has an about page and tasks for authentication, upload to OSS, translation and download.
- Translate to OBJ, 5 files: [About](how-to-docs/translate-to-obj-about-this-tutorial.md), [Translate](how-to-docs/translate-to-obj-task3-translate-source-file.md), [Download OBJ](how-to-docs/translate-to-obj-task4-download-obj-file.md).
- Translate a zip to STL, 5 files: [About](how-to-docs/translate-zip-to-stl-about-this-tutorial.md), [Translate](how-to-docs/translate-zip-to-stl-task3-translate-source-file.md), [Download STL](how-to-docs/translate-zip-to-stl-task4-download-stl-file.md).
- Translate a file with xrefs to STL, 5 files: [About](how-to-docs/translate-source-file-containing-xref-about-this-tutorial.md), [Translate](how-to-docs/translate-source-file-containing-xref-task3-translate-source-file.md), [Download STL](how-to-docs/translate-source-file-containing-xref-task4-download-stl-file.md).

### Tutorial: extract metadata and geometry (11 files)
- Extract metadata, 5 files: [About](how-to-docs/xtract-metadata-about-this-tutorial.md), [Translate](how-to-docs/xtract-metadata-task3-translate-source-file.md), [Extract metadata](how-to-docs/xtract-metadata-task4-extract_metadata.md). The authenticate and upload pages are also included.
- Extract geometry, 6 files: [About](how-to-docs/xtract-geometry-from-source-file-about-this-tutorial.md), [Extract metadata](how-to-docs/xtract-geometry-from-source-file-task4-extract_metadata.md), [Extract geometry](how-to-docs/xtract-geometry-from-source-file-task5-extract_geometry.md). The authenticate, upload and translate pages are also included.

### Where to start
- To translate a file for viewing, start with [Prepare a file for the Viewer](how-to-docs/prep-file4viewer-about-this-tutorial.md), then see [POST /job](http-docs/http-job-POST.md).
- To check translation status, use [GET manifest](http-docs/http-urn-manifest-GET.md).
- To read model data, use the metadata endpoints, starting with [GET metadata](http-docs/http-urn-metadata-GET.md).
- Every tutorial follows the same sequence: authenticate, upload to OSS, translate, then consume the output.
<!-- GENERATED:CONTENT_SUMMARY:END -->
