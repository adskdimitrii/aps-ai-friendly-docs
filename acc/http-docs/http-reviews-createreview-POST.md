# projects/{projectId}/reviews

Source: https://aps.autodesk.com/en/docs/acc/reference/http/reviews-createreview-POST/

---

Create a Review

POST

# projects/{projectId}/reviews

Creates a new review in the specified project using an existing approval workflow.

The review includes the selected files, workflow steps, reviewers, approval statuses, and related metadata.

Upon successful or failed review creation, this endpoint automatically triggers the `review.created-1.0 webhook` event. If a webhook subscription is configured for this event, your application receives the corresponding notification.

For more information about the Reviews tool, see the [Help documentation](https://help.autodesk.com/view/DOCS/ENU/?guid=Reviews).

For more details about Reviews webhooks, see the [Reviews Webhooks](https://aps.autodesk.com/en/docs/acc/v1/overview/field-guide/reviews/#reviews-webhooks/) section in the Field Guide.

Note that this endpoint is not compatible with BIM 360 projects.

## [Resource Information](#resource-information)

| Method and URI | POST https://developer.api.autodesk.com/construction/reviews/v1/projects/{projectId}/reviews |
| --- | --- |
| Authentication Context | Application or user-delegated (accepts both two-legged and three-legged access tokens) |
| Required OAuth Scopes | `data:write` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a two-legged access token obtained via a [Client Credentials Grant flow](../../oauth/how-to-docs/get-2-legged-token.md), or a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). <br>The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context. |
| --- | --- |
| x-user-id   string | The Autodesk ID of the user on whose behalf the request is made. Use this header to specify which user should be affected by the request. Your application must be configured to act on behalf of that user. <br>This header is only required when using two-legged authentication. It is not needed for three-legged authentication.<br>Only the user’s Autodesk ID (`autodeskId`) can be accepted. |
| x-ads-region   string | The region to which your request should be routed. If not set, the request is routed automatically but may incur a small latency increase. <br>Possible values: `US`, `EMEA`. For the full list of supported regions, see the [Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page. |
| Content-Type*   string | Must be `application/json` |

* Required

### Request

## [URI Parameters](#uri-parameters)

| projectId   string | The ID of the project. <br>Use the [Data Management API](https://aps.autodesk.com/en/docs/data/v2/) to retrieve the project ID. For more information, see the [Retrieve a Project ID](https://forge.autodesk.com/en/docs/acc/v1/tutorials/getting-started/retrieve-account-and-project-id/) tutorial. You can provide the project ID with or without the “**b.**" prefix.<br>Example with prefix: **b.563a4c30-e30d-4869-ac02-2a18b6447abe**Example without prefix: **563a4c30-e30d-4869-ac02-2a18b6447abe** |
| --- | --- |

### Request

## [Body Structure](#body-structure)

A request to create a new review in the specified project.

Expand all

| name*   string | The name of the review. Maximum length: 255 characters. <br>Max length: 255 |
| --- | --- |
| fileVersions*   array: object | The file versions to include in the review. Maximum: 1000 items. |
| urn*   string | The URN of the file version. <br>You can find this value by following the first four steps of the [Download a File](https://aps.autodesk.com/en/docs/acc/v1/tutorials/files/download-document-s3/) tutorial and noting the `included.id` field in the response. Note that the Step 4 request in the tutorial returns only the latest version of each file in the folder.<br>Use the `included.attributes.name` or `included.attributes.displayName` fields in the response to confirm you have the correct file. |
| workflowId*   string: UUID | The ID of the approval workflow used to create the review. <br>To list available workflows, call [GET workflows](http-reviews-workflows-GET.md). |
| notes   string | A note about the review. In the UI, this appears as the `Description` field. <br>Maximum length: 4096 characters.<br>Max length: 4096 |
| workflowOptions   object | Optional parameters that override approval workflow settings for this review (for example, steps, copy settings, or additional options). |
| copyFilesOptions   object | (`Copy approved files` in the UI) Option for copying approved files when the review is complete. |
| folderUrn   string | (`Then copy approved files to` in the UI) The URN of the target folder where approved files will be copied. <br>To find the folder URN, follow the first four steps of the [Upload Files to the Forma Files tool](https://aps.autodesk.com/en/docs/acc/v1/tutorials/files/upload-document-s3/) tutorial and note the `data.id` field in the response. Use `data.attributes.name` or `data.attributes.displayName` to confirm you have the correct folder. |
| steps   array: object | Assigns participants to the steps defined in the approval workflow. If omitted, the review inherits default candidates from the workflow. If provided, your assignments replace the defaults for that step. Multiple `REVIEWER` steps run sequentially in the order returned by [GET workflows](http-reviews-workflows-GET.md). |
| id*   string | The ID of the step in the approval workflow. Use this value to set the candidates for the step when creating the review. Retrieve step IDs by calling [GET workflows](http-reviews-workflows-GET.md). |
| candidates*   object | (Displayed in the UI when selecting Reviewers/Approvers for a step) Defines the users, roles, or companies to specify for this step of the approval workflow. At least one of the fields (`users`, `roles`, or `companies`) must be provided. |
| users   array: object | A list of individual users assigned as candidates for this step. |
| autodeskId*   string | The Autodesk ID of the user. To find the Autodesk IDs of users for a project, call [GET projects/users](http-admin-projectsprojectId-users-GET.md). |
| roles   array: object | A list of project roles assigned as candidates for this step. |
| autodeskId*   string | The Autodesk ID of the role. Note that we do not currently support finding details about roles for a project. |
| companies   array: object | A list of companies assigned as candidates for this step. |
| autodeskId*   string | The Autodesk ID of the company. To find the Autodesk IDs of companies for a project, call [GET companies](http-companies-GET.md). |

* Required

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 201   Created | The review was created successfully |
| --- | --- |
| 400   Bad Request | Bad request. The input parameters were invalid. |
| 401   Unauthorized | Authentication failed. Required authentication headers are missing or invalid. |
| 403   Forbidden | Forbidden. The user does not have permission to access this resource. |
| 404   Not Found | Not found. The resource does not exist or is inaccessible. |
| 429   Too Many Requests | Rate limit exceeded. Retry after the number of seconds in the Retry-After response header. |
| 500   Internal Server Error | An unexpected server error occurred. |

### Response

## [Header (429)](#header-429)

| Retry-After   integer | Seconds to wait before retrying the request. |
| --- | --- |

### Response

## [Body Structure (201)](#body-structure-201)

Expand all

| id   string: UUID | The unique identifier of the review. |
| --- | --- |
| sequenceId   int | A unique, auto-incrementing number assigned to the review when it is first submitted. <br>This ID does not change, even if the review is sent back to the initiator and goes through multiple rounds. It identifies the review within the project and reflects the order in which reviews were created. |
| name   string | The name of the review. |
| status   enum:string | The current status of the review. <br>Possible values: `OPEN`, `CLOSED`, `VOID`, `FAILED`. |
| currentStepId   string | The ID of the current step in the review. |
| currentStepDueDate   datetime: ISO 8601 | The due date of the current step. |
| createdBy   object | Information about the user who initiated the review. |
| autodeskId   string | The Autodesk ID of the initiator. |
| name   string | The name of the initiator. |
| createdAt   datetime: ISO 8601 | The date time when the review was initiated. |
| updatedAt   datetime: ISO 8601 | The date time when the review was last updated. |
| finishedAt   datetime: ISO 8601 | The date time when the review was completed. |
| archived   boolean | Indicates whether the review has been archived. <br>`true`: the review is archived.<br>`false`: (default) the review is active. |
| archivedBy   object | Information about the user who archived the review. |
| autodeskId   string | The Autodesk ID of the archiver. |
| name   string | The name of the archiver. |
| archivedAt   datetime: ISO 8601 | The date and time when the review was archived. If the review has not been archived, this value is `null`. |
| approvedBy   object | Information about the user who submitted the final workflow step. <br>Returns an empty object if the review has not yet been final-approved. |
| autodeskId   string | The Autodesk ID of the final approver. |
| name   string | The name of the final approver. |
| approvedAt   datetime: ISO 8601 | The date and time when the final workflow step was submitted. If the review has not yet been final-approved, this value is `null`. |
| workflowId   string: UUID | The unique identifier (UUID) of the approval workflow used to create this review. |
| nextActionBy   object | Information about the claimers and candidates responsible for the current step, including both key and optional reviewers. <br>Includes everyone listed in `nextActionByKey` and `nextActionByOptional`. |
| claimedBy   array: object | A list of users who have already claimed the current step. |
| autodeskId   string | The Autodesk ID of the user. |
| name   string | The name of the user. |
| candidates   object | Information about the users, roles, and companies who are eligible to take the next action in this step. |
| roles   array: object | Project roles that can act in this step. |
| autodeskId   string | The Autodesk ID of the role. |
| name   string | The name of the role. |
| users   array: object | Individual users who can act in this step. |
| autodeskId   string | The Autodesk ID of the user. |
| name   string | The name of the user. |
| companies   array: object | Companies that can act in this step. |
| autodeskId   string | The Autodesk ID of the company. |
| name   string | The name of the company. |
| nextActionByKey   object | Information about the key reviewers (`Key reviewers` in the UI) responsible for the current step. <br>Returns an empty object if no key reviewer has a pending task in the current step. |
| claimedBy   array: object | A list of users who have already claimed the current step. |
| autodeskId   string | The Autodesk ID of the user. |
| name   string | The name of the user. |
| candidates   object | Information about the users, roles, and companies who are eligible to take the next action in this step. |
| roles   array: object | Project roles that can act in this step. |
| autodeskId   string | The Autodesk ID of the role. |
| name   string | The name of the role. |
| users   array: object | Individual users who can act in this step. |
| autodeskId   string | The Autodesk ID of the user. |
| name   string | The name of the user. |
| companies   array: object | Companies that can act in this step. |
| autodeskId   string | The Autodesk ID of the company. |
| name   string | The name of the company. |
| nextActionByOptional   object | Information about the optional reviewers (`Optional reviewers` in the UI) responsible for the current step. <br>Returns an empty object if no optional reviewer has a pending task in the current step. |
| claimedBy   array: object | A list of users who have already claimed the current step. |
| autodeskId   string | The Autodesk ID of the user. |
| name   string | The name of the user. |
| candidates   object | Information about the users, roles, and companies who are eligible to take the next action in this step. |
| roles   array: object | Project roles that can act in this step. |
| autodeskId   string | The Autodesk ID of the role. |
| name   string | The name of the role. |
| users   array: object | Individual users who can act in this step. |
| autodeskId   string | The Autodesk ID of the user. |
| name   string | The name of the user. |
| companies   array: object | Companies that can act in this step. |
| autodeskId   string | The Autodesk ID of the company. |
| name   string | The name of the company. |

## [Example](#example)

The review was created successfully

### Request

```
curl -v 'https://developer.api.autodesk.com/construction/reviews/v1/projects/563a4c30-e30d-4869-ac02-2a18b6447abe/reviews' \
  -X 'POST' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a' \
  -H 'Content-Type: application/json' \
  -d '{
        "name": "The 2nd Floor Design Review",
        "fileVersions": [
          {
            "urn": "urn:adsk.wipprod:fs.file:vf.hC6k4hndRWaeIVhIjvHu8w?version=1"
          }
        ],
        "workflowId": "43c4fa9b-0cbc-4b57-a121-9d7d46a3eaa4",
        "notes": "For the No. 3 Building on the 2nd floor, please review the design and provide feedback.",
        "workflowOptions": {
          "copyFilesOptions": {
            "folderUrn": "urn:adsk.wipprod:fs.folder:co.CplBAmvXRWGqsvN1Nabvd2"
          },
          "steps": [
            {
              "id": "Lane_068sgjq",
              "candidates": {
                "users": [
                  {
                    "autodeskId": "HWUBNU689CRU"
                  }
                ],
                "roles": [
                  {
                    "autodeskId": "1473817"
                  }
                ],
                "companies": [
                  {
                    "autodeskId": "26980302"
                  }
                ]
              }
            }
          ]
        }
      }'

```

Show More

### Response

```
{
  "id": "37d5145b-c634-407c-b0b4-a65197e43fce",
  "sequenceId": 23,
  "name": "3rd Floor Design Review",
  "status": "OPEN",
  "currentStepId": "Lane_uJtTI3vjaF",
  "currentStepDueDate": "2024-11-09T01:42:16.600Z",
  "createdBy": {
    "autodeskId": "HWUBNU689CRU",
    "name": "James Smith"
  },
  "createdAt": "2024-11-06T01:42:17.476Z",
  "updatedAt": "2024-11-07T12:33:36.421Z",
  "finishedAt": "2024-11-10T02:33:17.336Z",
  "archived": false,
  "archivedBy": {
    "autodeskId": "TTFMLCMCRG5F",
    "name": "Tim Hudson"
  },
  "archivedAt": "2024-11-19T01:38:27.306Z",
  "approvedBy": {
    "autodeskId": "A96JX8NUKRLVFWSR",
    "name": "Tim Hudson"
  },
  "approvedAt": "2024-11-10T02:33:17.336Z",
  "workflowId": "0b43cedf-5c02-462b-8166-7dfbb13d3476",
  "nextActionBy": {
    "claimedBy": [
      {
        "autodeskId": "HWUBNU689CRU",
        "name": "James Smith"
      }
    ],
    "candidates": {
      "roles": [
        {
          "autodeskId": "1473817",
          "name": "Architect"
        }
      ],
      "users": [
        {
          "autodeskId": "HWUBNU689CRU",
          "name": "James Smith"
        }
      ],
      "companies": [
        {
          "autodeskId": "26980302",
          "name": "Autodesk Co. Ltd."
        }
      ]
    }
  },
  "nextActionByKey": {
    "claimedBy": [
      {
        "autodeskId": "HWUBNU689CRU",
        "name": "James Smith"
      }
    ],
    "candidates": {
      "roles": [
        {
          "autodeskId": "1473817",
          "name": "Architect"
        }
      ],
      "users": [
        {
          "autodeskId": "HWUBNU689CRU",
          "name": "James Smith"
        }
      ],
      "companies": [
        {
          "autodeskId": "26980302",
          "name": "Autodesk Co. Ltd."
        }
      ]
    }
  },
  "nextActionByOptional": {
    "claimedBy": [
      {
        "autodeskId": "HWUBNU689CRU",
        "name": "James Smith"
      }
    ],
    "candidates": {
      "roles": [
        {
          "autodeskId": "1473817",
          "name": "Architect"
        }
      ],
      "users": [
        {
          "autodeskId": "HWUBNU689CRU",
          "name": "James Smith"
        }
      ],
      "companies": [
        {
          "autodeskId": "26980302",
          "name": "Autodesk Co. Ltd."
        }
      ]
    }
  }
}

```

Show More
