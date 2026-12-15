# containers/:containerId/modelsets

Source: https://aps.autodesk.com/en/docs/acc/reference/http/mc-modelset-service-v3-get-model-sets-GET/

---

Model Set

GET

# containers/:containerId/modelsets

Retrieves a list of model sets in a given container that match the provided search parameters.

The response will contain a list of matching model sets, restricted by the number specified in the `pageLimit` property. If the number of matching model sets exceeds the `pageLimit`, the server will provide a non-null `continuationToken` property in the response. This token can be used in a subsequent call to the endpoint to retrieve additional results. The server may limit the number of model sets returned in the response based on its own maximum limit.

  Note that this endpoint is compatible with both BIM 360 and Forma projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/bim360/modelset/v3/containers/:containerId/modelsets |
| --- | --- |
| Authentication Context | user context required |
| Required OAuth Scopes | `data:read` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is obtained via a [three-legged](../../oauth/how-to-docs/get-3-legged-token.md) OAuth flow. |
| --- | --- |
| region   string | The region to which your request should be routed. If not set, the request is routed automatically but may incur a small latency increase. <br>For the full list of supported regions, see the [Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page.<br>The API continues to support `x-ads-region` for backward compatibility. |

* Required

### Request

## [URI Parameters](#uri-parameters)

| containerId   string: UUID | The GUID that uniquely identifies the container. |
| --- | --- |

### Request

## [Query Parameters](#query-parameters)

| pageLimit   int32 | The maximum number of model sets to be returned in a single page. If not set, the default page limit is used, as determined by the server. If set to higher than the server’s maximum limit then the server’s limit will be used. |
| --- | --- |
| continuationToken   string | The token indicating the start of the page. If not set, the first page is retrieved. |
| name   string | A model set name filter. This is an equality filter. |
| folderUrn   string | A folder URN filter. |
| includeDisabled   boolean | Determines whether to include disabled model sets. |
| includeDeleted   boolean | Determines whether to include deleted model sets. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Success |
| --- | --- |
| 400   Bad Request | The parameters of the requested operation are invalid. |
| 401   Unauthorized | The provided bearer token is not valid. |
| 403   Forbidden | The user or service represented by the bearer token does not have permission to perform this operation. |
| 404   Not Found | The requested resource could not be found. |
| 429   Too Many Requests | Rate limit exceeded. Wait some time before retrying. The `Retry-After` header might provide the amount of the time to wait. |
| 500   Internal Server Error | An unknown error occurred on the server. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| page   object | Paging information associated with a paging response. |
| --- | --- |
| continuationToken   string | A continuation token to retrieve the next page. |
| modelSets   array: object | List of model set summaries. <br>Max items: `20`. |
| modifiedBy   string | The unique identifier of the user who modified the model set. |
| modifiedTime   datetime: ISO 8601 | The date and time that the model set was modified. |
| modelSetId   string: UUID | The GUID that uniquely identifies the model set. |
| containerId   string: UUID | The GUID that uniquely identifies the container. |
| name   string | The name of the model set. |
| description   string | Additional information about the model set. |
| createdBy   string | The unique identifier of the user who created the model set. |
| createdTime   datetime: ISO 8601 | The date and time that the model set was created. |
| isDisabled   boolean | Indicates if new versions are created for model set changes. |
| isDeleted   boolean | Indicates whether the model set is deleted. |
| includedFolderCount   int | The number of folders included in this model set, refreshed every time the model set is accessed directly. |
| rootFolder   string | The URN of the root folder for this model set. |
| hasContentFilters   boolean | Indicates if the model set content has been filtered. |
| clashEngineVersion   int32 | Indicates the version of the Clash engine used to process this model set. |
| isDocumentLimitReached   boolean | Indicates whether the model set is currently blocked from creating new versions because it has reached the documents limit. |

### Response

## [Body Structure (400)](#body-structure-400)

Expand all

| type   string | The error code. |
| --- | --- |
| title   string | A short title for the error. |
| detail   string | A more detailed, human readable description of the error, assuming that this message is not localized and is therefore EN-US. UI consumers can use the error.type value to provide a localized version of this error for presentation. |
| errors   array: object | A set of specific validation errors that need to be fixed. |
| field   string | The field which failed validation. |
| title   string | A short title for the error. |
| detail   string | A more detailed, human readable description of the error, assuming that this message is not localized and is therefore EN-US. UI consumers can use the error.type value to provide a localized version of this error for presentation. |
| type   string | The error code. |

## [Example #1 (no query parameters)](#example-1-no-query-parameters)

### Request

```
curl -v 'https://developer.api.autodesk.com/bim360/modelset/v3/containers/f0f4f36a-ac64-687f-b132-8efe04b22454/modelsets' \
     -H 'Authorization: Bearer <token>'

```

## [Example #2 (with all query parameters)](#example-2-with-all-query-parameters)

### Request

```
curl -v 'https://developer.api.autodesk.com/bim360/modelset/v3/containers/f0f4f36a-ac64-687f-b132-8efe04b22454/modelsets?pageLimit=134&continuationToken=10&name=Formal+Coordination&folderUrn=urn%3aadsk.wipprod%3afs.folder%3aco.WI8roO18TU2Cl3P9y64z4w&includeDisabled=False&includeDeleted=True' \
     -H 'Authorization: Bearer <token>'

```

### Response (200)

```
{
  "page": {
    "continuationToken": "10"
  },
  "modelSets": [
    {
      "modifiedBy": "PD23PXGV8V3V",
      "modelSetId": "00fb28a5-e8a4-2755-562a-7c2f0fc87911",
      "containerId": "f0f4f36a-ac64-687f-b132-8efe04b22454",
      "name": "Formal Coordination",
      "description": "Space for coordinating all disciplines",
      "createdBy": "PD23PXGV8V3V",
      "createdTime": "2015-10-21T16:31:44.000Z",
      "isDisabled": true,
      "isDeleted": false,
      "includedFolderCount": 233,
      "rootFolder": "urn:adsk.wipprod:fs.folder:co.WI8roO18TU2Cl3P9y64z4w",
      "hasContentFilters": true,
      "isDocumentLimitReached": true
    }
  ]
}

```

Show More

### Response (400)

```
{
  "type": "BadInput",
  "title": "One or more input values in the request were bad",
  "detail": "The following parameters are invalid: containerId",
  "errors": [
    {
      "field": "containerId",
      "title": "Invalid parameter",
      "detail": "The value 'testing' is not valid.",
      "type": "BadInput"
    }
  ]
}

```

Show More
