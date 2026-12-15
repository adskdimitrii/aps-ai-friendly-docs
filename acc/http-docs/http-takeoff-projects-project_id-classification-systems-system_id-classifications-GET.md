# projects/{projectId}/classification-systems/{systemId}/classifications

Source: https://aps.autodesk.com/en/docs/acc/reference/http/takeoff-projects-project_id-classification-systems-system_id-classifications-GET/

---

Classification Systems

GET

# projects/{projectId}/classification-systems/{systemId}/classifications

This operation is deprecated and will be removed in a future version. We do not recommend using it in production applications.

Retrieves the classification hierarchy for a classification system.

Note that this endpoint is not applicable to projects that have migrated to the Classifications API. Calling it for such projects will return a `409 Conflict` error.

See the [Takeoff API Migration Guide](https://aps.autodesk.com/en/docs/acc/v1/overview/migration-guides/takeoff-classification-migration/) for migration instructions and before-and-after examples.

For more information, see the [Forma Configure Takeoff Settings](https://help.autodesk.com/view/TAKEOFF/ENU/?guid=Takeoff_General_Settings) help documentation.

To learn how this endpoint is used, see the [Takeoff Extract Inventory](../how-to-docs/takeoff-takeoff-extract-inventory.md) tutorial.

Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/construction/takeoff/v1/projects/{projectId}/classification-systems/{systemId}/classifications |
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

- projectIdstring: UUID The ID of the project. This corresponds to project ID in the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/), and can be specified in the form of “UUID” or b.”UUID”.To learn how to find the project ID, see the [Retrieve Forma hub and project ID](../how-to-docs/getting-started-retrieve-account-and-project-id.md) tutorial.
- systemIdstring: UUID The classification system ID. To find the ID, call [GET classification-systems](https://aps.autodesk.com/en/docs/acc/v1/reference/http/takeoff-projects-project_id-classification-systems-(Deprecated/)-GET/).

### Request

## [Query String Parameters](#query-string-parameters)

| offset   int | The classification index from which the pagination starts. This is zero-based. |
| --- | --- |
| limit   int | The maximum number of classification objects per page. <br>Acceptable values: `1-10000`.<br>Default value: `10000`. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Successfully retrieved the classification hierarchy. |
| --- | --- |
| 400   Bad Request | The parameters of the requested operation are invalid. |
| 401   Unauthorized | The provided bearer token is not valid. |
| 403   Forbidden | The user or service represented by the bearer token does not have permission to perform this operation. |
| 404   Not Found | The requested resource could not be found. |
| 409   Conflict | Project has migrated to CW-CS Classifications, Legacy Classifications are disabled. |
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
| results   array: object | List of classifications in the classification system. |
| code   string | The classification code. <br>Max length: 256 |
| parentCode   string | The classification parent code. <br>Its value may be `null`, indicating that this classification is at the top level of the hierarchy.<br>Max length: 256 |
| description   string | A description of the classification. <br>Max length: 256 |
| measurementType   enum:string | **Deprecated. Will be removed on September 15, 2025.**<br>The type of measurement.<br>Possible values: `AREA`, `COUNT`, `DISTANCE`, `VOLUME`. |

## [Example](#example)

Successfully retrieved the classification hierarchy.

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/takeoff/v1/projects/:projectId/classification-systems/:systemId/classifications?limit=10000' \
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
      "code": "A1010.20",
      "parentCode": "A1010",
      "description": "Concrete",
      "measurementType": "AREA"
    }
  ]
}

```

Show More
