# workitems

Source: https://aps.autodesk.com/en/docs/design-automation/v3/reference/http/workitems-POST/

---

POST

# workitems

The new WorkItem is always placed on a queue and later picked up by an engine.

The following limits apply:

Per-engine. These limits are enforced when the engine processes the workitem.

1. Processing time (LimitProcessingTime)
2. Total size of uncompressed bits for all referenced appbundles (LimitTotalUncompressedAppsSizePerActivity).

Service wide. These limits are enforced during workitem submission.

3. Total processing time per month (LimitMonthlyProcessingTimeInHours).

## [Resource Information](#resource-information)

| Method and URI | POST https://developer.api.autodesk.com/da/us-east/v3/workitems |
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
| DirectValueArgument   string | Simple string argument. This class represents string argument both in the workitem and job. Example: “value” |
| value   object | Simple json argument. This class represents json argument both in the workitem and job. Example: {“value”: {“key1”: “value1”, “key2”: “value2”}} |
| XrefTreeArgument   object | Represents an HTTP request argument in the workitem (see also BoundXrefTreeArgument). Note that when specifying the Activity with the parameter onDemand=’true’ this XrefTreeArgument will be ignored. |
| optional   boolean | Argument optionality. <br>Failure to download optional input arguments is OK. Failure to find or upload optional output arguments is OK.<br>Defaults to false. |
| localName   string | Provides default name of the file or folder on the processing server for this argument. The “local name” of an argument is determined by the following algorithm: <br>Use XrefTreeArgumentBase.LocalName if non-empty, otherwise next step.Use Autodesk.Das.Shared.Models.Parameter.LocalName if non-empty, otherwise next stepFail if Autodesk.Das.Shared.Models.Request.Url is a [data url](https://en.wikipedia.org/wiki/Data_URI_scheme), otherwise next step.Use the [Content-Disposition](http://www.w3.org/Protocols/rfc2616/rfc2616-sec19.html#sec19.5.1) header provided by Autodesk.Das.Shared.Models.Request.Url if the argument is an input (verb=get) and header is present, otherwise next step.Use the last segment Autodesk.Das.Shared.Models.Request.Url if the argument is an input (verb=get) and last segment of Autodesk.Das.Shared.Models.Request.Url is a filename (i.e. contains valid filename characters only and has an extension), otherwise next step.Use a unique generated name. |
| pathInZip   string | Denotes the “main file” in a zip. This attribute together with the Autodesk.Das.Shared.Models.Parameter.Zip attribute determine how zip files are handled. The following table describes the behavior:  | # | Activity | Workitem | Arg direction | Comments | | --- | --- | --- | --- | --- | | 1 | zip==true | pathInZip!=null | input | Zip is uncompressed to the folder specified in localname. Any path reference to this argument will expand to full path of pathInZip. | | 2 | zip==false | pathInZip!=null | input | Zip is uncompressed to the folder specified in localname. Any path reference to this argument will expand to full path of pathInZip. | | 3 | zip==true | pathInZip==null | input | If zip is provided then it is uncompressed to the folder specified in localname. Any path reference to this argument will expand to full path of localName. | | 4 | zip==false | pathInZip==null | input | If zip is provided then it is left compressed. Any variable referencing this argument will expand to full path of localName. | | 5 | zip==true | pathInZip!=null | output | Workitem will be rejected. | | 6 | zip==false | pathInZip!=null | output | Workitem will be rejected. | | 7 | zip==true | pathInZip==null | output | Output(s) at localName will be zipped if localName is a folder. | | 8 | zip==false | pathInZip==null | output | Output at localName will not be zipped. | |
| references   array: XrefTreeArgument |  |
| requestContent   string | Define request content. <br>For example, to receive data, POST/PUT requires request body which can be passed by ‘requestContent’. |
| url*   string | Url. |
| headers   object | Headers. |
| *   string | Type: dictionary<string, [*](#id4)> |
| verb   enum:string | Defines the operation for a parameter. get, refget, put, post, patch imply an HTTP operation on the url in the parameter. get and refget imply input parameters all others are output. For more information on `refget` see [this page](https://aps.autodesk.com/en/docs/design-automation/v3/developers_guide/reference-downloading/). Possible values: `get`, `refget`, `head`, `put`, `post`, `patch` |
| multiparts   object | Provide [multipart post](http://hc.apache.org/httpclient-3.x/methods/multipartpost.html) method to upload the results and multiparts can be empty if there is no “parameter” to provide. <br>It supports [Box](https://developer.box.com/reference#upload), [Google Drive](https://developers.google.com/drive/api/v3/manage-uploads#multipart) and [Amazon Simple Storage Service (S3)](https://docs.aws.amazon.com/AmazonS3/latest/dev/uploadobjusingmpu.html) services.<br>Examples of using argument “multiparts”:<br>Box:  | “multiparts”: | {“attributes”: {“name”: “result.txt”, “parent”: {“id”: “xxxxx”}}, “mydata”: “xxxxx”} | | --- | --- | <br>Google Drive:  | “multiparts”: | {“keys”: {“name”: “result.txt”, “parent” :[“xxxxx”]}} | | --- | --- | <br>Amazon Simple Storage Service (S3):  | “multiparts”: | {“key”: “result.txt”, “policy”: “xxxxx”, “x-amz-signature”: “xxxxx”, “x-amz-credential”: “xxxxx”, “x-amz-algorithm”: “AWS4-HMAC-SHA256”, “x-amz-date”: “20190820T000000Z”, “bucket”: “xxxxx”} | | --- | --- | |
| *   object | Type: dictionary<string, [*](#id6)> |
| signatures   object | Signatures for various WorkItem attributes. |
| activityId   string | Digital signature of the ActivityId. The client must supply this when using a 3-legged oauth token for submitting a WorkItem. |
| baseUrls   array: object | Digitally signed base urls that are allowed in the WorkItem. The client may supply these when using a 3-legged oauth token for submitting a WorkItem. |
| url*   string | The Url value. |
| signature*   string | The signature calculated for Url. |
| limitProcessingTimeSec   int | Max duration of processing in seconds per workitem (includes download and upload time). |
| priority   string | `(Beta)` Optional. The priority tier of this WorkItem.   - Supported values are `P1` and `P3`, case-insensitive.   - `P3`, the standard queue, is equivalent to leaving it out.   - Any other value is rejected with an error.   - Available for Revit. Coming soon for the other engines during the public beta. To check an engine, call [GET engines/:id](http-engines-id-GET.md) and look for `"priorityPass": true`.   - See [beta limits and terms](https://aps.autodesk.com/en/docs/design-automation/v3/developers_guide/beta-compute-options/).   - Send feedback and questions about the beta at [feedback.autodesk.com/flexiblecompute](https://feedback.autodesk.com/flexiblecompute). |
| memoryGb   int | `(Beta)` The memory (GB) available to process a WorkItem, only for Revit.   - Supported values are `32` and `64`.   - Defaults to `32`.   - See [beta limits and terms](https://aps.autodesk.com/en/docs/design-automation/v3/developers_guide/beta-compute-options/).   - Send feedback and questions about the beta at [feedback.autodesk.com/flexiblecompute](https://feedback.autodesk.com/flexiblecompute). |
| gpu   boolean | `(Beta)` Whether a GPU is available to process a WorkItem, only for Revit.   - Set it to `true` to use a GPU. It requires `memoryGb` set to `64`.   - Defaults to `false`.   - See [beta limits and terms](https://aps.autodesk.com/en/docs/design-automation/v3/developers_guide/beta-compute-options/).   - Send feedback and questions about the beta at [feedback.autodesk.com/flexiblecompute](https://feedback.autodesk.com/flexiblecompute). |

* Required

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Successfully create a new WorkItem. |
| --- | --- |
| 400   Bad Request | The request is invalid. `(Beta)` For example, when: <br>the request contains an unsupported `priority` value.`priority` is `P1` and Priority Pass is not available for the engine, or for the requested `memoryGb` and `gpu` values.the request would exceed the limit of one `P1` WorkItem per Client ID during the beta period.the request would exceed the limit of 5 `P3` WorkItems in progress per Client ID on the High Memory or GPU machine type during the beta period.`memoryGb` or `gpu` is sent for an engine other than Revit.`memoryGb` is not `32` or `64`.`gpu` is `true` without `memoryGb` set to `64`. |
| 403   Forbidden | The user is not authorized to create the WorkItem. |
| 413 | Payload is too large. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| status   enum:string | Status value of a WorkItem. Possible values: `pending`, `inprogress`, `cancelled`, `failedLimitProcessingTime`, `failedDownload`, `failedInstructions`, `failedUpload`, `failedUploadOptional`, `success` |
| --- | --- |
| progress   string | The current status of the workitem. |
| reportUrl   string | The detailed report about the workitem, report url is valid for one hour. Feel free to get refreshed URL with updated workitem status. |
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

## [Example 1](#example-1)

Successfully create a new WorkItem.

### Request

```
curl -v 'https://developer.api.autodesk.com/da/us-east/v3/workitems' \
  -X 'POST' \
  -H 'Authorization: Bearer <YOUR_ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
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
      }'

```

Show More

### Response

```
{
  "status": "pending",
  "stats": {
    "timeQueued": "2022-01-01T00:00:00Z"
  },
  "id": "wi1234"
}

```

## [Example 2](#example-2)

`(Beta)` Create a Revit WorkItem processed with 64 GB of memory and a GPU. Leave out `gpu` to process it with 64 GB of memory and no GPU.

### Request

```
curl -v 'https://developer.api.autodesk.com/da/us-east/v3/workitems' \
  -X 'POST' \
  -H 'Authorization: Bearer <YOUR_ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
        "activityId": "owner.DeleteWallsActivity+prod",
        "arguments": {
          "rvtFile": {
            "url": "urn:adsk.objects:os.object:mybucket/input.rvt"
          },
          "result": {
            "url": "urn:adsk.objects:os.object:mybucket/result.rvt",
            "verb": "put"
          }
        },
        "memoryGb": 64,
        "gpu": true
      }'

```

Show More

### Response

```
{
  "status": "pending",
  "stats": {
    "timeQueued": "2022-01-01T00:00:00Z"
  },
  "id": "wi1234"
}

```

The response to `POST /workitems` does not include `memoryGb` or `gpu`. [GET workitems/:id](http-workitems-id-GET.md) and [POST workitems/status](http-workitems-status-POST.md) return them, along with the WorkItem’s peak memory use.

## [Example 3](#example-3)

`(Beta)` Create a Revit WorkItem on the priority queue. Leave out `priority`, or set it to `P3`, to use the standard queue.

### Request

```
curl -v 'https://developer.api.autodesk.com/da/us-east/v3/workitems' \
  -X 'POST' \
  -H 'Authorization: Bearer <YOUR_ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
        "activityId": "owner.DeleteWallsActivity+prod",
        "arguments": {
          "rvtFile": {
            "url": "urn:adsk.objects:os.object:mybucket/input.rvt"
          },
          "result": {
            "url": "urn:adsk.objects:os.object:mybucket/result.rvt",
            "verb": "put"
          }
        },
        "priority": "P1"
      }'

```

Show More

### Response

```
{
  "status": "pending",
  "stats": {
    "timeQueued": "2022-01-01T00:00:00Z"
  },
  "id": "wi1234"
}

```

The response to `POST /workitems` does not include `priority`. [GET workitems/:id](http-workitems-id-GET.md) and [POST workitems/status](http-workitems-status-POST.md) return `priority` with the value `P1` for a WorkItem that ran on a priority queue.
