# users/me

Source: https://aps.autodesk.com/en/docs/acc/reference/http/issues-users-me-GET/

---

Issues Profile

GET

# users/me

Returns the current user permissions.

Note that if a user with *View and assign issues for their company* permissions attempts to assign a user from a another company to the issue, it will return an error.
You can verify a user’s assignment permissions by checking the `permittedActions` or `permissionLevels` attributes.

This operation is available to everyone.

Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/construction/issues/v1/projects/{projectId}/users/me |
| --- | --- |
| Authentication Context | User-delegated only (accepts only three-legged access tokens) |
| Required OAuth Scopes | `data:read` |
| Data Format | JSON |

### Request

## [Headers](#headers)

- Authorization*string Must be `Bearer <token>`, where `<token>` is a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context.
- x-ads-regionstring The region to which your request should be routed. If not set, the request is routed automatically but may incur a small latency increase. Possible values: `US`, `EMEA`.For the full list of supported regions, see the [Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page.

* Required

### Request

## [URI Parameters](#uri-parameters)

| projectId   string: UUID | The ID of the project. <br>Use the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/) to retrieve the project ID. For more information, see the [Retrieve a Project ID](https://forge.autodesk.com/en/docs/acc/v1/tutorials/getting-started/retrieve-account-and-project-id/) tutorial. You need to convert the project ID into a project ID for the Forma API by removing the “**b.**" prefix. For example, a project ID of **b.**a4be0c34a-4ab7 translates to a project ID of a4be0c34a-4ab7. |
| --- | --- |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Success |
| --- | --- |
| 400   Bad Request | Invalid input |
| 403   Forbidden | Unauthorized |
| 404   Not Found | Project not found |
| 500   Internal Server Error | Internal server error |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| id   string | The user’s Autodesk ID. |
| --- | --- |
| isProjectAdmin   boolean | States whether the current logged in user is a system admin. |
| canManageTemplates   boolean | Not relevant |
| issues   object |  |
| new   object | If this object appears in the response, it indicates that the user can create and modify issues. |
| permittedActions   array: string | The list of actions permitted for the user for this issue in its current state. <br>Possible Values: `assign_all` (can assign another user from another company to the issue), `assign_same_company` (can only assign another user from the same company to the issue), `clear_assignee`, `copy` (can copy the issue), `delete`, `add_comment`, `add_attachment`, `remove_attachment`.<br>The following values are not relevant: `add_attachment`, `remove_attachment`.<br>Note that additional values may be added in the future. |
| permittedAttributes   array: string | A list of attributes you are allowed to open a new issue. `issueTypeId`, `linkedDocument`, `links`, `ownerId`, `officialResponse`, `rootCauseId`, `snapshotUrn` are not applicable. <br>Possible Values: `title`, `description`, `issueTypeId`, `issueSubtypeId`, `status`, `assignedTo`, `assignedToType`, `dueDate`, `locationId`, `locationDetails`, `linkedDocuments`, `links`, `ownerId`, `rootCauseId`, `officialResponse`, `customAttributes`, `snapshotUrn`, `startDate`, `published`, `deleted`, `watchers`.<br>Note that additional values may be added in the future. |
| permittedStatuses   array: string | A list of available statuses for the project. <br>Possible values: `draft`, `open`, `pending`, `in_progress`, `completed`, `in_review`, `not_approved`, `in_dispute`, `closed`.<br>For more information about statuses, see the [Help documentation](https://help.autodesk.com/view/BUILD/ENU/?guid=Issues_Statuses).<br>Note that additional values may be added in the future. |
| permitted_actions   array: string | Not relevant |
| permitted_attributes   array: string | Not relevant |
| permitted_statuses   array: string | Not relevant |
| filter   object | Not relevant |
| permittedStatuses   array: string | Not relevant |
| permissionLevels   array: string | The permission level of the user. Each permission level corresponds to a combination of values in the response. For example, a combination of `read` and `create` in the response, corresponds to a *Full visibility* permission level. <br>Note that if a user with *View and assign issues for their company* permissions attempts to assign a user from a another company to the issue, it will return an error. In addition, the user can both create and view issues for their own company. You can also verify a user’s assignment permissions by checking the `permittedActions` or `permissionLevels` attributes.<br>*Edit, view, and assign* This permission level is split into two sub-levels:  > *View and assign to their company* (previously known as *Create for my company*) : `create` and the `permittedActions` array must include `assign-same-company`  *View issues for their company. Assign issues to anyone.* : `create` and the `permittedActions` array must include `assign-all` *Full visibility* (previously known as *Create for other companies*): `create`, `read`*Manage issues*: `create`, `read`, `write`<br>Possible values: `create`, `read`, `write`.<br>Note that additional values may be added in the future.<br>For more details about the permission levels, see [Issues Permissions](https://help.autodesk.com/view/BUILD/ENU/?guid=Issues_Permissions). |

## [Example](#example)

Success

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/issues/v1/projects/:projectId/users/me' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a'

```

### Response

```
{
  "id": "BXQXL7646C2R",
  "isProjectAdmin": true,
  "canManageTemplates": "",
  "issues": {
    "new": {
      "permittedActions": [
        "add_comment"
      ],
      "permittedAttributes": [
        "title"
      ],
      "permittedStatuses": [
        "draft",
        "open",
        "pending",
        "in_progress",
        "completed",
        "in_review",
        "not_approved",
        "in_dispute",
        "closed"
      ],
      "permitted_actions": [
        "add_comment"
      ],
      "permitted_attributes": [
        "title"
      ],
      "permitted_statuses": [
        "open"
      ]
    },
    "filter": {
      "permittedStatuses": [
        "draft",
        "open",
        "pending",
        "in_progress",
        "completed",
        "in_review",
        "not_approved",
        "in_dispute",
        "closed"
      ]
    }
  },
  "permissionLevels": [
    "read"
  ]
}

```

Show More
