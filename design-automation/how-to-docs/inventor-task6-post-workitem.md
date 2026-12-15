# Task 6 – Submit a WorkItem

Source: https://aps.autodesk.com/en/docs/design-automation/v3/tutorials/inventor/task6-post-workitem/

---

# Task 6 – Submit a WorkItem

When you post a WorkItem to the Automation Service, you are instructing the service to execute an Activity.

The relationship between an Activity and a WorkItem can be thought of as the relationship between a “function definition” and “function call”.
Named parameters of the Activity have corresponding named arguments of the WorkItem.
Like in function calls, optional parameters of the Activity can be skipped and left unspecified while posting a WorkItem.

By the end of this task, you will be able to:
> - Create a WorkItem to execute an Activity.
> - Check if execution succeeded or failed.
> - Get the URL to the execution log file.

You will use the following operations to work with WorkItems in this task:

| HTTP Request | Description |
| --- | --- |
| [POST /workitems](../http-docs/http-workitems-POST.md) | Creates a new WorkItem and queues it for processing. |
| [GET /workitems/{id}](../http-docs/http-workitems-id-GET.md) | Gets the status of a specific WorkItem. |

## [Step 1 - Create a WorkItem](#step-1-create-a-workitem)

To create a WorkItem to execute the Activity ChangeParamActivity:

### Request
> ```
> curl -X POST \
> 'https://developer.api.autodesk.com/da/us-east/v3/workitems' \
> -H 'Content-Type: application/json' \
> -H 'Authorization: Bearer <YOUR_ACCESS_TOKEN>' \
> -d '{
> "activityId": "<YOUR_APP_NICKNAME>.ChangeParamActivity+my_current_version",
> "arguments": {
> "InventorDoc": {
> "url": "urn:adsk.objects:os.object:<YOUR_BUCKET_KEY>/<OBJECT_KEY_4_INPUT_FILE>",
> "verb": "get",
> "headers": {
> "Authorization": "Bearer <YOUR_ACCESS_TOKEN>"
> }
> },
> "InventorParams": {
> "url": "data:application/json,{\"height\":\"16 in\", \"width\":\"10 in\"}"
> },
> "OutputIpt": {
> "url": "urn:adsk.objects:os.object:<YOUR_BUCKET_KEY>/<RESIZED_IPT_FILENAME>",
> "verb": "put",
> "headers": {
> "Authorization": "Bearer <YOUR_ACCESS_TOKEN>"
> }
> },
> "OutputBmp": {
> "url": "urn:adsk.objects:os.object:<YOUR_BUCKET_KEY>/<GENERATED_BMP_FILENAME>",
> "verb": "put",
> "headers": {
> "Authorization": "Bearer <YOUR_ACCESS_TOKEN>"
> }
> }
> }
> }'
>
> ```
>
>
> Show More

**Note**
> | Attribute | Description |
> | --- | --- |
> | `activityId` | The fully qualified id of the activity (owner.activity+alias) this WorkItem will execute. |
> | `arguments` | The argument list that is required by the Activity (`ChangeParamActivity`):       - `InventorDoc` - The signed URL to download the input file that will be processed by the WorkItem.   - `InventorParams` - The new height and width specified as a JSON object.   - `OutputIpt` - Information required to upload the resized IPT file to OSS.   - `OutputBmp` - Information required to upload the generated BMP image to OSS. |
> | `priority` | `(Beta)` Coming soon. Optional. The priority tier of this WorkItem.       - Supported values are `P1` and `P3`, case-insensitive.   - `P3`, the standard queue, is equivalent to leaving it out.   - Any other value is rejected with an error.   - See [beta limits and terms](https://aps.autodesk.com/en/docs/design-automation/v3/developers_guide/beta-compute-options/).   - Send feedback and questions about the beta at [feedback.autodesk.com/flexiblecompute](https://feedback.autodesk.com/flexiblecompute). |
>
> The response contains the `id` of the posted WorkItem:
>
> ```
> {
> "status": "pending",
> "stats": {
> "timeQueued": "2023-09-27T08:52:30.7161306Z"
> },
> "id": "<YOUR_WORKITEM_ID>"
> }
>
> ```

## [Step 2 - Check status of the WorkItem](#step-2-check-status-of-the-workitem)

WorkItems are queued before they are processed.
A WorkItem’s processing time will vary depending on the size and complexity of the input files, the type of processing done by the AppBundle, and the size of the output files.

In this walkthrough, you will be checking the WorkItem status to see if it has completed.
However, the best practice is to use the `onComplete` argument when submitting a WorkItem.
The onComplete argument lets you specify a callback URL, which will be called once the WorkItem is completed.
For more information see the documentation on callbacks [here](https://aps.autodesk.com/en/docs/design-automation/v3/developers_guide/callbacks/).

You can check the status of a WorkItem by calling `[GET] /workitems/{id}`:

### Request

```
curl -X GET \
  'https://developer.api.autodesk.com/da/us-east/v3/workitems/<YOUR_WORKITEM_ID> \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <YOUR_ACCESS_TOKEN>'

```

### Response

```
{
    "status": "success",
    "reportUrl": "https://dasprod-store.s3.amazonaws.com/workItem/<YOUR_APP_NICKNAME>/<YOUR_WORKITEM_ID>/report.txt?..(Truncated)",
    "stats": {
        "timeQueued": "2023-09-27T08:52:30.7161306Z",
        "timeDownloadStarted": "2023-09-27T08:52:30.882113Z",
        "timeInstructionsStarted": "2023-09-27T08:52:31.6418619Z",
        "timeInstructionsEnded": "2023-09-27T08:52:55.0320553Z",
        "timeUploadEnded": "2023-09-27T08:52:55.4675607Z",
        "timeFinished": "2023-09-27T08:52:55.9182974Z",
        "bytesDownloaded": 134691,
        "bytesUploaded": 360182
    },
    "id": "<YOUR_WORKITEM_ID>"
}

```

Show More

| Attribute | Description |
| --- | --- |
| `status` | Indicates if execution is pending, successful, failed or cancelled. |
| `reportUrl` | The URL to get the report log for this WorkItem’s execution. |

## [Additional notes](#additional-notes)

`(Beta)` Priority Pass is coming soon for Inventor during the public beta. Until then, a `P1` request for Inventor is rejected with an error. To check whether it is available, call [GET engines/:id](../http-docs/http-engines-id-GET.md) and look for `"priorityPass": true`.

The optional WorkItem attribute `priority` places a WorkItem in a priority queue. Priority affects the position of the WorkItem in the queue; it is not a commitment on queue time, processing time or completion time. During the beta, each client ID can have one `P1` WorkItem. A second `P1` request is rejected with an error that includes the reason.

**Process a priority WorkItem**

To use a priority queue, add `"priority": "P1"` to the WorkItem payload.

```
{
  "activityId": "<YOUR_APP_NICKNAME>.ChangeParamActivity+my_current_version",
  "arguments": { ... },
  "priority": "P1"
}

```

For when to use Priority Pass, the beta limits and the beta terms, see [High Memory, GPU and Priority Pass (Beta)](https://aps.autodesk.com/en/docs/design-automation/v3/developers_guide/beta-compute-options/). Send feedback and questions about the beta at [feedback.autodesk.com/flexiblecompute](https://feedback.autodesk.com/flexiblecompute).
