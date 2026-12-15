# projects/{projectId}/lifecycle:mark-for-deletion

Source: https://aps.autodesk.com/en/docs/acc/reference/http/admin-projectsprojectId-lifecycle-mark-for-deletion-POST/

---

projects/:id/lifecycle:mark-for-deletion

POST

# projects/{projectId}/lifecycle:mark-for-deletion

Transitions the specified project to `pendingDelete` status, initiating a 30-day grace period before permanent deletion. Only projects in `archived` status can be marked for deletion.

Note that the `Authorization` header token can be obtained either via a [three-legged](../../oauth/how-to-docs/get-3-legged-token.md) OAuth flow, or via a [two-legged](../../oauth/how-to-docs/get-2-legged-token.md) Oauth flow *with user impersonation*, for which the `User-Id` header is required.

During the grace period, the project is no longer accessible for regular operations but can be restored to `archived` status by calling [POST projects/:projectId/lifecycle:restore](http-admin-projectsprojectId-lifecycle-restore-POST.md). After the grace period expires, the project is unrecoverable.

Before calling this endpoint, call [GET projects/:projectId/lifecycle:list-transitions](http-admin-projectsprojectId-lifecycle-list-transitions-GET.md) to verify that `mark-for-deletion` is available for the project.

For the complete workflow, see the [Delete Projects](https://aps.autodesk.com/en/docs/acc/v1/tutorials/admin-delete-projects/) tutorial.

Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | POST https://developer.api.autodesk.com/construction/admin/v1/projects/:projectId/lifecycle:mark-for-deletion |
| --- | --- |
| Authentication Context | User-delegated only (accepts only three-legged access tokens) |
| Required OAuth Scopes | `account:write` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). <br>The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context. |
| --- | --- |
| Content-Type*   string | Must be `application/json` |
| Region   string | Specifies the region where your request should be routed. If not set, the request is routed automatically, which may result in a slight increase in latency. <br>Possible values: `US`, `EMEA`. For a complete list of supported regions, see the [Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page. |
| User-Id   string | The ID of a user on whose behalf your request is acting. <br>Your app has access to all users specified by the administrator in the SaaS integrations UI. Provide this header value to identify the user to be affected by the request.<br>You can use either the user’s Forma ID (`id`), or their Autodesk ID (`autodeskId`).<br>Note that this header is required for hub Admin POST, PATCH, and DELETE endpoints if you want to use a 2-legged authentication context. This header is optional for hub Admin GET endpoints. |

* Required

### Request

## [URI Parameters](#uri-parameters)

| projectId   string: UUID | The ID of the project. This corresponds to the project ID in the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/). To convert a project ID in the Data Management API into a project ID in the Forma API, remove the “**b.**" prefix. For example, `b.a4be0c34a-4ab7` becomes `a4be0c34a-4ab7`. |
| --- | --- |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 204   No Content | The request has succeeded, no content returned. |
| --- | --- |
| 400   Bad Request | The request could not be understood by the server due to malformed syntax. |
| 401   Unauthorized | Request has not been applied because it lacks valid authentication credentials for the target resource. |
| 403   Forbidden | The server understood the request but refuses to authorize it. |
| 404   Not Found | The resource could not be found. |
| 409   Conflict | The request could not be completed due to a conflict with the current state of the resource. |
| 429   Too Many Requests | User has sent too many requests in a given amount of time. |
| 500   Internal Server Error | An unexpected error occurred on the server. |
| 503   Service Unavailable | Server is not ready to handle the request. |

### Response

## [Body Structure (204)](#body-structure-204)

Response for 204 has no body.

## [Example](#example)

The request has succeeded, no content returned.

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/admin/v1/projects/367d5cc2-9008-462c-96e5-c9491db85d93/lifecycle:mark-for-deletion' \
  -X 'POST' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a' \
  -H 'Content-Type: application/json'

```

### Response

```
204 No Content

```
