# projects/{projectId}/assigned-structures

Source: https://aps.autodesk.com/en/docs/acc/reference/http/takeoff-projects-project_id-assigned-structures-GET/

---

Assigned Structures

GET

# projects/{projectId}/assigned-structures

Retrieves the classification structures (trees) that have been assigned to a Takeoff project. These structures are defined in the [Classifications API](https://aps.autodesk.com/en/docs/acc/v1/overview/field-guide/classifications/).

To retrieve the full details of a classification structure, call [GET trees/{treeId}](http-classifications-trees-treeId-GET.md) in the Classifications API.

To create a classification structure, call [POST trees:import](http-classifications-treesimport-POST.md) in the Classifications API. To assign a classification structure to a Takeoff project, call [POST assigned-structures:batch-add](http-takeoff-projects-project_id-assigned-structuresbatch-add-POST.md).

For more information about Takeoff, see the [Takeoff Help](https://help.autodesk.com/view/TAKEOFF/ENU/?guid=Getting_Started_Takeoff) documentation.

Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/construction/takeoff/v1/projects/{projectId}/assigned-structures |
| --- | --- |
| Authentication Context | User context required |
| Required OAuth Scopes | `data:read` |
| Data Format | JSON |

### Request

## [Headers](#headers)

- Authorization*string Must be `Bearer <token>`, where `<token>` is a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context.
- regionstring Specifies the region where the service is located. Possible values: `US`, `EMEA`. For the full list of supported regions, see the [Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page.

* Required

### Request

## [URI Parameters](#uri-parameters)

| projectId   string: UUID | The ID of the project. <br>This corresponds to project ID in the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/), and can be specified in the form of “UUID” or b.”UUID”.<br>To learn how to find the project ID, see the [Retrieve Forma hub and project ID](../how-to-docs/getting-started-retrieve-account-and-project-id.md) tutorial. |
| --- | --- |

### Request

## [Query String Parameters](#query-string-parameters)

| offset   int | The number of results to skip before returning data. This is zero-based. For example, `offset=2` skips the first two results. |
| --- | --- |
| limit   int | The maximum number of assigned structures per page. <br>Acceptable values: `1-5`.<br>Default value: `5`. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Successfully retrieved the project assigned structures. |
| --- | --- |
| 400   Bad Request | The parameters of the requested operation are invalid. |
| 401   Unauthorized | The provided bearer token is not valid. |
| 403   Forbidden | The user or service represented by the bearer token does not have permission to perform this operation. |
| 404   Not Found | The requested resource could not be found. |
| 429   Too Many Requests | Rate limit exceeded; wait some time before retrying. The ‘Retry-After’ header might provide the amount of the time to wait. |
| 500   Internal Server Error | An unknown error occurred on the server. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| pagination   object | The pagination object. |
| --- | --- |
| limit   int | The maximum number of objects per page. |
| nextUrl   string | The URL path that returns the next page of data. |
| offset   int | The object number from which the pagination starts. This is zero-based. |
| results   array: object | A list of classification structures assigned to the project. |
| structureId   string: UUID | The ID of the classification structure (tree). Classification trees are defined in the [Classifications API](https://aps.autodesk.com/en/docs/acc/v1/reference/http/classifications/). Use the value of the `id` field returned by [GET trees/{treeId}](http-classifications-trees-treeId-GET.md). |
| createdAt   datetime: ISO 8601 | The date and time when the assigned structure was added to the project, in the following format: `YYYY-MM-DDThh:mm:ssZ`. |
| createdBy   string | The Autodesk ID of the user who added the assigned structure to the project. To find details about the user call [GET users](https://aps.autodesk.com/en/docs/acc/v1/reference/http/admin-projectsprojectId-users-GET/). |

## [Example](#example)

Successfully retrieved the project assigned structures.

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/takeoff/v1/projects/:projectId/assigned-structures?limit=2' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a'

```

### Response

```
{
  "pagination": {
    "limit": 2,
    "nextUrl": "https://developer.api.autodesk.com/construction/takeoff/v1/resources?limit=2&offset=0",
    "offset": 0
  },
  "results": [
    {
      "structureId": "4d5a4fd0-0fb8-11ed-aef7-0242ac120002",
      "createdAt": "2019-11-20T10:42:54.304Z",
      "createdBy": "Z56MMDCCC6YA"
    }
  ]
}

```

Show More
