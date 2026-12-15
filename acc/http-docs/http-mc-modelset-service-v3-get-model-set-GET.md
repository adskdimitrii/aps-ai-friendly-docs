# containers/:containerId/modelsets/:modelSetId

Source: https://aps.autodesk.com/en/docs/acc/reference/http/mc-modelset-service-v3-get-model-set-GET/

---

Model Set

GET

# containers/:containerId/modelsets/:modelSetId

Retrieves a requested model set based on the model set ID.

Returns the requested model set object.

  Note that this endpoint is compatible with both BIM 360 and Forma projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/bim360/modelset/v3/containers/:containerId/modelsets/:modelSetId |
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
| modelSetId   string: UUID | The GUID that uniquely identifies the model set. |

### Request

## [Query Parameters](#query-parameters)

| showIncludedFolders   boolean | Whether to populate the included folders array. Set to `false` if the array is not required. Defaults to `true`. |
| --- | --- |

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

| modifiedBy   string | The unique identifier of the user who modified the model set. |
| --- | --- |
| modifiedTime   datetime: ISO 8601 | The date and time that the model set was modified. |
| modelSetId   string: UUID | The GUID that uniquely identifies the model set. |
| modelSetType   enum: string | The type of content this model set tracks. <br>Possible values: `Plans`, `ProjectFiles`. |
| containerId   string: UUID | The GUID that uniquely identifies the container. |
| rootFolder   string | The URN of the root folder for this model set. |
| folders   array: object | The ModelSetFolders that determine the documents included in the model set. |
| folderUrn   string | The ID of the folder in your project (can be found using the Data Management API). |
| includedFolders   array: object | The sub-folders included in this model set, as determined by any defined content filters. |
| folderUrn   string | The ID of the folder in your project (can be found using the Data Management API). |
| folderName   string | The name of the folder in your project. |
| parentFolderUrn   string | The ID of the parent folder in your project. |
| name   string | The name of the model set. This name must be unique within the specified container. <br>Min length: `1`. Max length: `64`. |
| description   string | A textual description of the model set. <br>Min length: `1`. Max length: `1024`. |
| createdBy   string | The unique identifier of the user who created the model set. |
| createdTime   datetime: ISO 8601 | The date and time that the model set was created. |
| accessedTime   datetime: ISO 8601 | The date and time that the model set was last accessed. |
| isInactive   boolean | Indicates that versions of this model set have not been accessed recently. |
| isDisabled   boolean | If set to true, a model set version is not automatically created following changes to documents within the model set. |
| isDeleted   boolean | Indicates whether the model set is deleted. |
| tipVersion   int32 | The version number of the most recent version of the model set. |
| clashEngineVersion   int32 | Indicates the version of the Clash engine used to process this model set. |
| permission   enum: string | An action that can be performed on a model set. <br>Possible values: `Edit`, `Read`. |
| contentFilters   object | Filters to apply to the content in your Coordination Space to exclude models by folder or other data. |
| explicitFolders   array: string | An explicit list of folder IDs to include in the Coordination Space (can be found using the Data Management API). <br>Max items: `100`. |
| recursiveFolders   array: string | A list of recursive folder IDs to include in the Coordination Space (can be found using the Data Management API). <br>Max items: `100`. |
| globalFileFormat   array: string | A list of file extensions that represent the global file format filter. <br>Min items: `1`. Max items: `25`. |
| fileExtensions   object | A dictionary of explicit or recursive folder URNs mapped to a file extension object that specifies the chosen file extensions for a given set of folder URNs. |
| checksum   string | An opaque string describing the current state of the object, used to prevent update collisions. |
| hasContentFilters   boolean | Indicates if the model set content has been filtered. |
| includedFolderCount   int | The number of folders included in this model set, refreshed every time the model set is accessed directly. |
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
curl -v 'https://developer.api.autodesk.com/bim360/modelset/v3/containers/f0f4f36a-ac64-687f-b132-8efe04b22454/modelsets/00fb28a5-e8a4-2755-562a-7c2f0fc87911' \
     -H 'Authorization: Bearer <token>'

```

## [Example #2 (with all query parameters)](#example-2-with-all-query-parameters)

### Request

```
curl -v 'https://developer.api.autodesk.com/bim360/modelset/v3/containers/f0f4f36a-ac64-687f-b132-8efe04b22454/modelsets/00fb28a5-e8a4-2755-562a-7c2f0fc87911?showIncludedFolders=True' \
     -H 'Authorization: Bearer <token>'

```

### Response (200)

```
{
  "modifiedBy": "PD23PXGV8V3V",
  "modelSetId": "00fb28a5-e8a4-2755-562a-7c2f0fc87911",
  "modelSetType": "Plans",
  "containerId": "f0f4f36a-ac64-687f-b132-8efe04b22454",
  "rootFolder": "urn:adsk.wipprod:fs.folder:co.WI8roO18TU2Cl3P9y64z4w",
  "folders": [
    {
      "folderUrn": "urn:adsk.wipprod:fs.folder:co.WI8roO18TU2Cl3P9y64z4w"
    }
  ],
  "includedFolders": [
    {
      "folderUrn": "urn:adsk.wipprod:fs.folder:co.WI8roO18TU2Cl3P9y64z4w",
      "folderName": "Structure",
      "parentFolderUrn": "urn:adsk.wipprod:fs.folder:co.WI8roO18TU2Cl3P9y64z4w"
    }
  ],
  "name": "Formal Coordination",
  "description": "Space for coordinating all disciplines",
  "createdBy": "PD23PXGV8V3V",
  "createdTime": "2015-10-21T16:31:44.000Z",
  "accessedTime": "2015-10-21T16:33:02.000Z",
  "isInactive": true,
  "isDisabled": true,
  "isDeleted": false,
  "tipVersion": 120,
  "permission": "Edit",
  "contentFilters": {
    "explicitFolders": [
      "urn:adsk.wipprod:fs.folder:co.WI8roO18TU2Cl3P9y64z4w"
    ],
    "recursiveFolders": [
      "urn:adsk.wipprod:fs.folder:co.WI8roO18TU2Cl3P9y64z4w"
    ]
  },
  "checksum": "7215ee9c7d9dc229d2921a40e899ec5f",
  "hasContentFilters": true,
  "includedFolderCount": 233,
  "isDocumentLimitReached": true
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
