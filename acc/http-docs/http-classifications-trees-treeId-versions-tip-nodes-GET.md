# trees/{treeId}/versions/tip/nodes

Source: https://aps.autodesk.com/en/docs/acc/reference/http/classifications-trees-treeId-versions-tip-nodes-GET/

---

Nodes

GET

# trees/{treeId}/versions/tip/nodes
> Retrieves the nodes from the latest version (tip version) of a classification tree.
>
> Use this endpoint after importing or reimporting a tree to retrieve its current node hierarchy.
>
> For more information about managing classifications in Forma, see the [Library Help documentation](https://help.autodesk.com/view/DOCS/ENU/?guid=Component_Library).
>
> To retrieve the metadata for a specific tree, call [GET trees/{treeId}](http-classifications-trees-treeId-GET.md).
>
> For examples of retrieving nodes before and after reimporting a tree, see the [Delete a Node from a Tree](../how-to-docs/classifications-delete-node.md) and [Restore a Deleted Node in a Tree](../how-to-docs/classifications-restore-node.md) tutorials.
>
> Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/construction/classifications/v1/projects/{projectId}/trees/{treeId}/versions/tip/nodes |
| --- | --- |
| Authentication Context | User context required |
| Required OAuth Scopes | `data:read` |
| Data Format | JSON |

### Request

## [Headers](#headers)

- Authorization*string Must be `Bearer <token>`, where `<token>` is a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context.
- Regionstring The region to which your request should be routed. If not set, the request is routed automatically but may incur a small latency increase. Examples include: US, EMEA.For the full list of supported regions, see the [Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page.

* Required

### Request

## [URI Parameters](#uri-parameters)

- projectIdstring: UUID The ID of the project. Use the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/) to retrieve the project ID. For more information, see the [Retrieve a Project ID](https://forge.autodesk.com/en/docs/acc/v1/tutorials/getting-started/retrieve-account-and-project-id/) tutorial.You need to convert the project ID into a project ID for the Forma API by removing the b. prefix. For example, a project ID of b.a4be0c34a-4ab7 translates to a project ID of a4be0c34a-4ab7.
- treeIdstring: UUID The unique identifier of the classification tree. To find the ID, call [GET trees](http-classifications-trees-GET.md).

### Request

## [Query String Parameters](#query-string-parameters)

| limit   int | The maximum number of results to return per page. Acceptable values are 1-10000. Default value: 100. |
| --- | --- |
| offset   int | The number of results to skip before returning results. Use this together with limit to paginate through results. Default value: 0. |
| includeDeleted   boolean | true: includes deleted nodes in the response.  > false: excludes deleted nodes from the response. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Successfully retrieved the nodes from the latest version (tip version) of the classification tree |
| --- | --- |
| 304   Not Modified | The requested resource has not been modified since the last request |
| 401   Unauthorized | Invalid or missing authorization header. |
| 403   Forbidden | The user is not authorized to perform this operation. |
| 404   Not Found | The specified project or tree was not found. |
| 429   Too Many Requests | Rate limit exceeded. See the [Classifications Rate Limits](https://aps.autodesk.com/en/docs/acc/v1/overview/rate-limits/classifications-rate-limits/) page. |
| 500   Internal Server Error | An unexpected error occurred on the server. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| pagination   object | Pagination details for the result set. |
| --- | --- |
| limit   int | The maximum number of results to return per page. |
| offset   int | The number of results to skip before returning results. |
| totalResults   int | The total number of results available in the collection. |
| nextUrl   string | The absolute URL of the next page of results, or `null` if there are no additional results. |
| results   array: object | A list of nodes from the latest version (tip version) of the classification tree. |
| id   string: UUID | The identifier of the node within the returned tree version. |
| externalId   string: UUID | Not relevant. Do not use or rely on this field. It will be removed in a future release. |
| name   string | The display name of the node. |
| nodeCode   string | A code that uniquely identifies the node within the tree. |
| parentNodeId   string: UUID | The identifier of the node’s immediate parent within the returned tree version. null for root-level nodes. |
| parentNodeExternalId   string: UUID | Not relevant. Do not use or rely on this field. It will be removed in a future release. |
| order   int | The position of the node among its sibling nodes under the same parent. |
| isDeleted   boolean | true: the node has been deleted in the returned tree version.  > false: the node is active in the returned tree version. |

## [Example](#example)

Successfully retrieved the nodes from the latest version (tip version) of the classification tree

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/classifications/v1/projects/0195f158-6f95-7fb0-b008-4cde506166dd/trees/0295f158-6f95-7fb0-b008-4cde506166ee/versions/tip/nodes' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a'

```

### Response

```
{
  "pagination": {
    "limit": 10,
    "offset": 0,
    "totalResults": 10,
    "nextUrl": "https://developer.api.autodesk.com/construction/classifications/v1/projects/{projectId}/trees/{treeId}/versions/tip/nodes?limit=10&offset=10"
  },
  "results": [
    {
      "id": "0195f158-6f95-7fb0-b008-4cde506166de",
      "externalId": "0195f158-6f95-7fb0-b008-4cde506166de",
      "name": "Floor 1",
      "nodeCode": "FLOOR-1",
      "parentNodeId": "0195f158-6f95-7fb0-b008-4cde506166df",
      "parentNodeExternalId": "0195f158-6f95-7fb0-b008-4cde506166df",
      "order": 1,
      "isDeleted": false
    }
  ]
}

```

Show More
