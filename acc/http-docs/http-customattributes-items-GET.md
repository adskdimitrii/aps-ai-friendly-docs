# projects/{projectId}/custom-attribute-definitions/{customAttributeDefinitionId}/items

Source: https://aps.autodesk.com/en/docs/acc/reference/http/customattributes-items-GET/

---

CustomAttributeDefinitions

GET

# projects/{projectId}/custom-attribute-definitions/{customAttributeDefinitionId}/items

Retrieves the selectable options for a large drop-down list (`largeList`) custom attribute definition. To identify large drop-down list definitions and retrieve the definition ID required for this endpoint, call [GET projects/{projectId}/custom-attribute-definitions](http-customattributes-custom-attribute-definitions-GET.md).

For regular drop-down list definitions whose `type` is `array`, the selectable options are returned in `arrayOptions` by the same endpoint.

Note that the public API does not currently support creating large drop-down list custom attribute definitions.

Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/construction/files/v1/projects/{projectId}/custom-attribute-definitions/{customAttributeDefinitionId}/items |
| --- | --- |
| Authentication Context | User context optional |
| Required OAuth Scopes | `data:read` |
| Data Format | JSON |

### Request

## [Headers](#headers)

- Authorization*string Must be `Bearer <token>`, where `<token>` is a two-legged access token obtained via a [Client Credentials Grant flow](../../oauth/how-to-docs/get-2-legged-token.md), or a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context.
- x-user-idstring The ID of a user on whose behalf your request is acting.
Your app has access to all users specified by the administrator in the SaaS integrations UI. Provide this header value to identify the user to be affected by the request. You can use either the user’s Forma ID (`id`), or their Autodesk ID (`autodeskId`).Note that this header is required for a 2-legged authentication context.

* Required

### Request

## [URI Parameters](#uri-parameters)

- projectIdstring: UUID The ID of the project. Use the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/) to retrieve the project ID. For more information, see the [Retrieve a Project ID](https://forge.autodesk.com/en/docs/acc/v1/tutorials/getting-started/retrieve-account-and-project-id/) tutorial. You need to convert the project ID into a project ID for the Forma API by removing the “**b.**" prefix. For example, a project ID of **b.**a4be0c34a-4ab7 translates to a project ID of a4be0c34a-4ab7.
- customAttributeDefinitionIdint The ID of the large drop-down list custom attribute definition. To find the ID, call [GET projects/{projectId}/custom-attribute-definitions](http-customattributes-custom-attribute-definitions-GET.md).

### Request

## [Query String Parameters](#query-string-parameters)

| offset   int | The number of results to skip before starting to return data. For example, to skip the first 20 results, include `offset=20` in the query string. For more details, see the [JSON API Paging Help documentation](https://jsonapi.org/format/#fetching-pagination). |
| --- | --- |
| limit   int | The maximum number of results to return per page. Possible values: `1`–`1000`. Default value: `200`. For example, to return up to 500 items per page, use `limit=500`. |
| searchText   string | Filters results by the item value (`results.value`) or description (`results.description`). Returns items where either field contains the specified string. Matching is case-insensitive. |
| sort   enum:string | Sorts items by value (`results.value`) or description (`results.description`), in ascending (`asc`) or descending (`desc`) order. <br>Possible values: `value asc`, `value desc`, `description asc`, `description desc`. If you omit this parameter, items are returned in insertion order. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Successfully retrieved large drop-down options |
| --- | --- |
| 400   Bad Request | Operation failed because the request is invalid. For example, the specified custom attribute definition is not of type `largeList`, or the sort value is unsupported. |
| 401   Unauthorized | Invalid or missing authorization header. Verify the Bearer token and try again. |
| 403   Forbidden | The user does not have permission to perform this operation. |
| 404   Not Found | The specified custom attribute definition was not found, or the user does not have permission to access it. |
| 500   Internal Server Error | An unexpected error occurred on the server while processing the request. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| results   array: object | The list of large drop-down options. |
| --- | --- |
| value   string | The value displayed as a selectable option in the large drop-down list. <br>Max length: 32 |
| description   string | An optional description that provides additional information about the selectable option. Returns an empty string when no description has been provided. <br>Max length: 255 |
| pagination   object | Information about the paginated results. |
| totalResults   int | The total number of large drop-down options. |
| offset   int | The number of options skipped before returning the results. |
| limit   int | The maximum number of options returned per page. |
| nextUrl   string | The URL for retrieving the next page of options. Returns an empty string when the current page is the last page. |

## [Example](#example)

Successfully retrieved large drop-down options

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/files/v1/projects/c0337487-5b66-422b-a284-c273b424af54/custom-attribute-definitions/278684/items?limit=200&searchText=ABC&sort=value asc' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a'

```

### Response

```
{
  "results": [
    {
      "value": "ABC-003",
      "description": "Item ABC-003"
    }
  ],
  "pagination": {
    "totalResults": 500,
    "offset": 0,
    "limit": 200,
    "nextUrl": "https://developer.api.autodesk.com/construction/files/v1/projects/e495f579-52ca-4eb5-9d0f-b38192072687/custom-attribute-definitions/278684/items?offset=200&limit=200"
  }
}

```

Show More
