# workitems/batch

Source: https://aps.autodesk.com/en/docs/design-automation/v3/reference/http/workitems-batch-POST/

---

POST

# workitems/batch

The new WorkItems are always placed on the queue and later picked up by an engine.

The following limits apply:

Per-engine. These limits are enforced when the engine processes the workitem.

1. Processing time (LimitProcessingTime)
2. Total size of uncompressed bits for all referenced appbundles (LimitTotalUncompressedAppsSizePerActivity).

Service wide. These limits are enforced during workitem submission.

3. Total processing time per month (LimitMonthlyProcessingTimeInHours).
4. Maximum number of WorkItems in the request is **100**.
5. Activity has to be the same for all WorkItems.

## [Resource Information](#resource-information)

| Method and URI | POST https://developer.api.autodesk.com/da/us-east/v3/workitems/batch |
| --- | --- |
| Authentication Context | user context optional |
| Required OAuth Scopes | `code:all` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is obtained via either a [two-legged](../../oauth/how-to-docs/get-2-legged-token.md) or [three-legged](../../oauth/how-to-docs/get-3-legged-token.md) OAuth flow. |
| --- | --- |
| Content-Type*   string | Must be `application/json` |

* Required

### Request

## [Body Structure](#body-structure)

Expand all

| id   string | Id. |
| --- | --- |
| activityId*   string | Reference to the Activity that this WorkItem will invoke. Examples: MyPlot+Prod (an Activity created by the caller) or Autodesk.PlotToPdf (an Activity created by someone else and shared with this caller). |
| arguments   object | Arguments of the WorkItem. Named parameters of an Activity have corresponding named arguments of a WorkItem. |
| *   any of | Type: dictionary<string, [*](#id2)> |
| StringArgument   object | Simple string argument. This class represents string argument both in the workitem and job. |
| value   string |  |
| XrefTreeArgument   object | Represents an HTTP request argument in the workitem (see also BoundXrefTreeArgument). Note that when specifying the Activity with the parameter onDemand=’true’ this XrefTreeArgument will be ignored. |
| optional   boolean | Argument optionality. <br>Failure to download optional input arguments is OK. Failure to find or upload optional output arguments is OK.<br>Defaults to false. |
| localName   string | Provides default name of the file or folder on the processing server for this argument. The “local name” of an argument is determined by the following algorithm: <br>Use XrefTreeArgumentBase.LocalName if non-empty, otherwise next step.Use Autodesk.Das.Shared.Models.Parameter.LocalName if non-empty, otherwise next stepFail if Autodesk.Das.Shared.Models.Request.Url is a [data url](https://en.wikipedia.org/wiki/Data_URI_scheme), otherwise next step.Use the [Content-Disposition](http://www.w3.org/Protocols/rfc2616/rfc2616-sec19.html#sec19.5.1) header provided by Autodesk.Das.Shared.Models.Request.Url if the argument is an input (verb=get) and header is present, otherwise next step.Use the last segment Autodesk.Das.Shared.Models.Request.Url if the argument is an input (verb=get) and last segment of Autodesk.Das.Shared.Models.Request.Url is a filename (i.e. contains valid filename characters only and has an extension), otherwise next step.Use a unique generated name. |
| pathInZip   string | Denotes the “main file” in a zip. This attribute together with the Autodesk.Das.Shared.Models.Parameter.Zip attribute determine how zip files are handled. The following table describes the behavior:  | # | Activity | Workitem | Arg direction | Comments | | --- | --- | --- | --- | --- | | 1 | zip==true | pathInZip!=null | input | Zip is uncompressed to the folder specified in localname. Any path reference to this argument will expand to full path of pathInZip. | | 2 | zip==false | pathInZip!=null | input | Zip is uncompressed to the folder specified in localname. Any path reference to this argument will expand to full path of pathInZip. | | 3 | zip==true | pathInZip==null | input | If zip is provided then it is uncompressed to the folder specified in localname. Any path reference to this argument will expand to full path of localName. | | 4 | zip==false | pathInZip==null | input | If zip is provided then it is left compressed. Any variable referencing this argument will expand to full path of localName. | | 5 | zip==true | pathInZip!=null | output | Workitem will be rejected. | | 6 | zip==false | pathInZip!=null | output | Workitem will be rejected. | | 7 | zip==true | pathInZip==null | output | Output(s) at localName will be zipped if localName is a folder. | | 8 | zip==false | pathInZip==null | output | Output at localName will not be zipped. | |
| references   array: XrefTreeArgument |  |
| requestContent   string | Define request content. <br>For example, to receive data, POST/PUT requires request body which can be passed by ‘requestContent’. |
| url*   string | Url. |
| headers   object | Headers. |
| *   string | Type: dictionary<string, [*](#id4)> |
| verb   enum:string | Defines the operation for a parameter. get, put, post, patch imply an HTTP operation on the url in the parameter. read implies that the string value of parameter should be read. get and read imply input parameters all others are output. Possible values: `get`, `head`, `put`, `post`, `patch`, `read` |
| multiparts   object | Provide [multipart post](http://hc.apache.org/httpclient-3.x/methods/multipartpost.html) method to upload the results and multiparts can be empty if there is no “parameter” to provide. <br>It supports [Box](https://developer.box.com/reference#upload), [Google Drive](https://developers.google.com/drive/api/v3/manage-uploads#multipart) and [Amazon Simple Storage Service (S3)](https://docs.aws.amazon.com/AmazonS3/latest/dev/uploadobjusingmpu.html) services.<br>Examples of using argument “multiparts”:<br>Box:  | “multiparts”: | {“attributes”: {“name”: “result.txt”, “parent”: {“id”: “xxxxx”}}, “mydata”: “xxxxx”} | | --- | --- | <br>Google Drive:  | “multiparts”: | {“keys”: {“name”: “result.txt”, “parent” :[“xxxxx”]}} | | --- | --- | <br>Amazon Simple Storage Service (S3):  | “multiparts”: | {“key”: “result.txt”, “policy”: “xxxxx”, “x-amz-signature”: “xxxxx”, “x-amz-credential”: “xxxxx”, “x-amz-algorithm”: “AWS4-HMAC-SHA256”, “x-amz-date”: “20190820T000000Z”, “bucket”: “xxxxx”} | | --- | --- | |
| *   object | Type: dictionary<string, [*](#id6)> |
| signatures   object | Signatures for various WorkItem attributes. |
| activityId   string | Digital signature of the ActivityId. The client must supply this when using a 3-legged oauth token for submitting a WorkItem. |
| baseUrls   array: object | Digitally signed base urls that are allowed in the WorkItem. The client may supply these when using a 3-legged oauth token for submitting a WorkItem. |
| url*   string | The Url value. |
| signature*   string | The signature calculated for Url. |
| limitProcessingTimeSec   int | Max duration of processing in seconds per workitem (includes download and upload time). |
| priority   string | `(Beta)` The priority tier of the WorkItem: `P1` or `P3`, case-insensitive.   - Defaults to `P3`, the standard queue; `P3` is equivalent to omitting the field. `P1` places the WorkItem in a priority queue.   - Priority affects queue position only; it is not a commitment on queue time, processing time or completion time.   - The first WorkItem in the request decides the tier for the whole batch. The priority values of later WorkItems are validated but do not change routing.   - Available for Revit. Coming soon for the other engines during the public beta. To check an engine, call [GET engines/:id](http-engines-id-GET.md) and look for `"priorityPass": true`.   - If `P1` is not available for the engine, the whole request fails with `400`. It does not fall back to the standard queue. |

* Required

`(Beta)` `memoryGb` and `gpu` are not yet supported on this endpoint. A request where any WorkItem sets `memoryGb`, even to `32`, or sets `gpu` to `true`, returns `400`. To use them, submit each WorkItem with [POST workitems](http-workitems-POST.md).

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Successfully create a batch of new WorkItems. |
| --- | --- |
| 400   Bad Request | The request is invalid. `(Beta)` For example, when: <br>the request contains an unsupported `priority` value.the first WorkItem sets `priority` to `P1` and Priority Pass is not available for the engine.the request would exceed the limit of one `P1` WorkItem per Client ID during the beta period.any WorkItem sets `memoryGb`, or sets `gpu` to `true`. |
| 403   Forbidden | The user is not authorized to create the WorkItem. |
| 413 | Payload is too large. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| status   enum:string | Status value of a WorkItem. Possible values: `pending`, `inprogress`, `cancelled`, `failedLimitProcessingTime`, `failedDownload`, `failedInstructions`, `failedUpload`, `failedUploadOptional`, `success` |
| --- | --- |
| progress   string | The current status of the workitem. |
| reportUrl   string | The detailed report about the workitem, report url is valid for 24 hours from first receiving it. |
| stats   object | Basic statistics about workitem processing. |
| timeQueued   datetime: ISO 8601 | The time in UTC when the workitem was queued. |
| timeDownloadStarted   datetime: ISO 8601 | The time in UTC when the system started processing the workitem by transferring input data to the processing node. |
| timeInstructionsStarted   datetime: ISO 8601 | The time in UTC when the system finished downloading input and started processing instructions from the Activity associated with this workitem. |
| timeInstructionsEnded   datetime: ISO 8601 | The time in UTC when the system finished executing instructions and started uploading outputs. |
| timeUploadEnded   datetime: ISO 8601 | The time in UTC when the system finished uploading outputs. |
| timeFinished   datetime: ISO 8601 | The time in UTC when the system finished the workitem and reported the status. |
| bytesDownloaded   int | The file size of bytes the job downloads for input. |
| bytesUploaded   int | The file size of bytes the job uploads for output. |
| id   string | A GUID used to identify the WorkItem submitted successfully. |

## [Example](#example)

Successfully create a batch of new WorkItems.

### Request

```
curl -v 'https://developer.api.autodesk.com/da/us-east/v3/workitems/batch' \
  -X 'POST' \
  -H 'Authorization: Bearer <YOUR_ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '[
        {
          "activityId": "owner.ChangeParams+prod",
          "arguments": {
            "InventorDoc": {
              "url": "https://s3-us-east-1.amazonaws.com/inventorio-prod/documentation/APIBasics/Box.ipt"
            },
            "InventorParams": {
              "url": "data:application/json,{\"height\":\"16 in\", \"width\":\"10 in\"}"
            },
            "OutputIpt": {
              "url": "https://developer.api.autodesk.com/oss/v2/signedresources/2922c578-da22-4a35-a943-6cfeb4484009?region=US",
              "headers": {
                "Authorization": "",
                "Content-type": "application/octet-stream"
              },
              "verb": "put"
            },
            "OutputBmp": {
              "url": "https://developer.api.autodesk.com/oss/v2/signedresources/a4717873-88db-49c1-9f41-98705a199622?region=US",
              "headers": {
                "Authorization": "",
                "Content-type": "application/octet-stream"
              },
              "verb": "put"
            }
          }
        }
      ]'

```

Show More

### Response

```
[
  {
    "status": "pending",
    "stats": {
      "timeQueued": "2022-01-01T00:00:00Z"
    },
    "id": "wi1234"
  }
]

```

Show More
