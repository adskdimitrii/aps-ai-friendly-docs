# trees/{treeId}

Source: https://aps.autodesk.com/en/docs/acc/reference/http/classifications-trees-treeId-PATCH/

---

Trees

PATCH

# trees/{treeId}

Updates a tree’s name or description. Trees that are derived from an account-level source tree cannot be updated using this endpoint. If the tree is a source tree that is not derived from an account tree, the same update is propagated to its derived trees.
> For more information about managing classifications in Forma, see the [Library Help documentation](https://help.autodesk.com/view/DOCS/ENU/?guid=Component_Library).
>
> To retrieve tree metadata before updating, call [GET trees/{treeId}](http-classifications-trees-treeId-GET.md).
>
> Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | PATCH https://developer.api.autodesk.com/construction/classifications/v1/projects/{projectId}/trees/{treeId} |
| --- | --- |
| Authentication Context | User context required |
| Required OAuth Scopes | `data:write` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). <br>The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context. |
| --- | --- |
| Region   string | The region to which your request should be routed. If not set, the request is routed automatically but may incur a small latency increase.  > Examples include: US, EMEA.<br>For the full list of supported regions, see the [Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page. |
| Content-Type*   string | Must be `application/json` |

* Required

### Request

## [URI Parameters](#uri-parameters)

- projectIdstring: UUID The ID of the project. Use the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/) to retrieve the project ID. For more information, see the [Retrieve a Project ID](https://forge.autodesk.com/en/docs/acc/v1/tutorials/getting-started/retrieve-account-and-project-id/) tutorial.You need to convert the project ID into a project ID for the Forma API by removing the b. prefix. For example, a project ID of b.a4be0c34a-4ab7 translates to a project ID of a4be0c34a-4ab7.
- treeIdstring: UUID The unique identifier of the classification tree. To find the ID, call [GET trees](http-classifications-trees-GET.md).

### Request

## [Body Structure](#body-structure)

| name   string | The name of the tree. <br>Max length: 256 |
| --- | --- |
| description   string | The description of the tree. <br>Max length: 256 |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Successfully updated the classification tree |
| --- | --- |
| 400   Bad Request | The request could not be understood by the server due to malformed syntax or missing request headers. |
| 401   Unauthorized | Invalid or missing authorization header. |
| 403   Forbidden | The user is not authorized to perform this operation. |
| 404   Not Found | The specified project or tree was not found. |
| 409   Conflict | The request conflicts with the current state of the resource. |
| 429   Too Many Requests | Rate limit exceeded. See the [Classifications Rate Limits](https://aps.autodesk.com/en/docs/acc/v1/overview/rate-limits/classifications-rate-limits/) page. |
| 500   Internal Server Error | An unexpected error occurred on the server. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| id   string: UUID | The unique identifier of the classification tree. |
| --- | --- |
| name   string | The name of the tree. |
| description   string | The description of the tree. |
| isBasedOnAccountTree   boolean | Deprecated :   true : the tree is linked to an account-level source tree and changes to the source may propagate to this tree.     <br>false : the tree is either standalone or was originally based on an account tree but has since been disconnected.<br>Use treeConnectionType instead. A value of connected corresponds to isBasedOnAccountTree=true. Values of standalone or disconnected correspond to isBasedOnAccountTree=false |
| treeConnectionType | The connection state of the tree. standalone: not derived from another tree. connected: derived from another tree and linked to it. disconnected: derived from another tree but disconnected from it. |
| anyOf | The connection state of the tree. standalone: not derived from another tree. connected: derived from another tree and linked to it. disconnected: derived from another tree but disconnected from it. |
| 0   enum:string | Will always be: `standalone` |
| 1   enum:string | Will always be: `connected` |
| 2   enum:string | Will always be: `disconnected` |
| originalTreeId   string: UUID | The ID of the source tree this tree was based on. This can be a tree from the same project or from an account-level library. Returns `null` if the tree was not derived from another tree. |
| createdAt   datetime: ISO 8601 | The date and time when the tree was created, in the following format YYYY-MM-DDTHH:mm:ss.SSSZ (ISO 8601) in UTC. For example `2018-07-22T15:05:58.033Z`. |
| updatedAt   datetime: ISO 8601 | The date and time when the tree was last updated, in the following format: YYYY-MM-DDTHH:mm:ss.SSSZ (ISO 8601) in UTC. For example, `2018-07-22T15:05:58.033Z`. Note that this value is also updated when a new version is published. |
| createdBy   string | The Autodesk ID of the user who created the tree. To find the name of user, call [GET users](http-admin-projectsprojectId-users-GET.md). |
| updatedBy   string | The Autodesk ID of the user who last updated the tree. To find the name of user, call [GET users](http-admin-projectsprojectId-users-GET.md). |

## [Example](#example)

Successfully updated the classification tree

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/classifications/v1/projects/0195f158-6f95-7fb0-b008-4cde506166dd/trees/0295f158-6f95-7fb0-b008-4cde506166ee' \
  -X 'PATCH' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a' \
  -H 'Content-Type: application/json' \
  -d '{
        "name": "Locations",
        "description": ""
      }'

```

Show More

### Response

```
{
  "id": "0295f158-6f95-7fb0-b008-4cde506166ee",
  "name": "Locations",
  "description": "Structure of places on the building site",
  "isBasedOnAccountTree": false,
  "treeConnectionType": "standalone",
  "originalTreeId": "0195f158-6f95-7fb0-b008-4cde506166dd",
  "createdAt": "2018-07-22T15:05:58.033Z",
  "updatedAt": "2018-07-22T15:05:58.033Z",
  "createdBy": "A3RGM375QTZ7",
  "updatedBy": "A3RGM375QTZ7"
}

```

Show More
