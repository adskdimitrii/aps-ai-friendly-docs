# webhooks/v1/systems/{system}/hooks

Source: https://aps.autodesk.com/en/docs/webhooks/reference/http/systems-system-hooks-POST/

---

Create Webhooks for All Events

POST

# webhooks/v1/systems/{system}/hooks

Adds a new webhook to receive notifications of all events for the specified system.

## [Resource Information](#resource-information)

| Method and URI | POST https://developer.api.autodesk.com/webhooks/v1/systems/{system}/hooks |
| --- | --- |
| Authentication Context | Application or user-delegated (accepts both two-legged and three-legged access tokens) |
| Required OAuth Scopes | `data:read` `data:write` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a two-legged access token obtained via a [Client Credentials Grant flow](../../oauth/how-to-docs/get-2-legged-token.md), or a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). <br>The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context. |
| --- | --- |
| region   string | The geographical location (region) of the server the request must be executed on. This also corresponds to the region where Webhook data is stored. It is also the location of the server that will make requests to your callback URL. Possible values: <br>`US` - (Default) Data center dedicated to serve the United States region.`EMEA` - Data center dedicated to serve the European Union, Middle East, and Africa regions.`AUS` - Data center dedicated to serve the Australia region.`CAN` - Data center dedicated to serve the Canada region.`DEU` - Data center dedicated to serve the Germany region.`IND` - Data center dedicated to serve the India region.`JPN` - Data center dedicated to serve the Japan region.`GBR` - Data center dedicated to serve the United Kingdom region.<br>**Note:** You can specify the region using three methods: the `region` header, the `x-ads-region` header, and the `region` query parameter. The `region` header takes precedence over the `x-ads-region` header, and the `x-ads-region` header takes precedence over the `region` query parameter. |
| x-ads-region   string | The geographical location (region) of the server the request must be executed on. This also corresponds to the region where Webhook data is stored. It is also the location of the server that will make requests to your callback URL. Possible values: <br>`US` - (Default) Data center dedicated to serve the United States region.`EMEA` - Data center dedicated to serve the European Union, Middle East, and Africa regions.`AUS` - Data center dedicated to serve the Australia region.`CAN` - Data center dedicated to serve the Canada region.`DEU` - Data center dedicated to serve the Germany region.`IND` - Data center dedicated to serve the India region.`JPN` - Data center dedicated to serve the Japan region.`GBR` - Data center dedicated to serve the United Kingdom region.<br>**Note:** You can specify the region using three methods: the `region` header, the `x-ads-region` header, and the `region` query parameter. The `region` header takes precedence over the `x-ads-region` header, and the `x-ads-region` header takes precedence over the `region` query parameter. |
| Content-Type*   string | Must be `application/json` |

* Required

### Request

## [URI Parameters](#uri-parameters)

| system   string | The ID of the system the webhook applies to. For example `data` for Data Management. See [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/) for a full list of supported systems and their IDs. |
| --- | --- |

### Request

## [Query String Parameters](#query-string-parameters)

| region   enum:string | The geographical location (region) of the server the request must be executed on. This also corresponds to the region where Webhook data is stored. It is also the location of the server that will make request to your callback URL. Possible values: <br>`US` - (Default) Data center dedicated to serve the United States region.`EMEA` - Data center dedicated to serve the European Union, Middle East, and Africa regions.`AUS` - Data center dedicated to serve the Australia region.`CAN` - Data center dedicated to serve the Canada region.`DEU` - Data center dedicated to serve the Germany region.`IND` - Data center dedicated to serve the India region.`JPN` - Data center dedicated to serve the Japan region.`GBR` - Data center dedicated to serve the United Kingdom region.<br>**Note:** You can specify the region using three methods: the `region` header, the `x-ads-region` header, and the `region` query parameter. The `region` header takes precedence over the `x-ads-region` header, and the `x-ads-region` header takes precedence over the `region` query parameter. |
| --- | --- |

### Request

## [Body Structure](#body-structure)

Expand all

| callbackUrl*   string | The URL to send notifications to when the event is triggered. |
| --- | --- |
| autoReactivateHook   boolean | `true`: Automatically reactivate the webhook if it becomes `inactive`. <br>`false`: (Default) Do not reactivate the webhook if it becomes `inactive`.<br>See [Event Delivery Guarantees](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/event-delivery-guarantees/) for more information on how the webhooks service handles reactivation. |
| hookAttribute   object | Contains a JSON object for storing user-defined custom information. The maximum size of this object must be less than 1KB. |
| *   object | Contains a user-defined JSON object for storing custom information. The maximum size of this object must be less than 1KB. |
| scope*   object | Specifies the extent to which the event is monitored. For example, if the scope is set to `folder`, the webhooks service will generate notifications for the specified event occurring in that folder and any subfolders or contained items. |
| folder   string | The URN of the folder to set the scope to. By setting the scope to this URN, you are limiting the webhook to generate notifications for events only for that specific folder and its subfolders. This option is valid only for webhooks for the Data Management service. <br>See [Creating a Webhook and Listening to Data Management Events](../how-to-docs/create-a-hook-data-management.md) for more information. |
| workflow   string | The ID of a Model Derivative workflow to set the scope to. By setting the scope to this workflow you are limiting the webhook to generate notification only for events with that workflow ID. This option is valid only for webhooks for the Model Derivative service. <br>See [Creating a Webhook and Listening to Model Derivative Events](../how-to-docs/create-a-hook-model-derivative.md) for more information. |
| token   string | A secret token that is used to generate a hash signature, which is passed along with notification requests to the callback URL. <br>See the [Secret Token](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/basics/#secret-token) section in API Basics for more information. |
| hookExpiry   string | The date and time the webhook will expire, formatted as an ISO 8601 date/time string. If you do not specify this field or set it to null, the webhook will never expire. |
| filter   string | A Jsonpath expression that you can use to filter the callbacks you receive. <br>See [Callback Filtering](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/callback-filtering/) for more information. |
| hubId   string | The ID of the hub that contains the entity that you want to monitor. Specify this field if the user calling this operation is a member of a large number of projects. <br>For BIM 360, a Data Management Hub ID corresponds to an Account ID. For Forma, a Data Management Hub ID corresponds to a Forma Hub ID. To convert either to a Data Management Hub ID, prefix the ID with `b.` For example, a BIM 360 Account ID or Forma Hub ID of `c8b0c73d-3ae9` translates to a Data Management Hub ID of `b.c8b0c73d-3ae9`. |
| projectId   string | The ID of the project that contains the entity that you want to monitor. Specify this field if the user calling this operation is a member of a large number of projects. <br>BIM 360 and Forma project IDs are different from Data Management project IDs. To convert BIM 360 or Forma Project IDs to Data Management Project IDs, prefix them with `b.` For example, a Project ID of c8b0c73d-3ae9 becomes `b.c8b0c73d-3ae9`. |
| tenant   string | The tenant associated with the event. If a tenant is specified on the webhook, either the event’s tenant must match the webhook’s tenant, or the `scopeValue` of the event must match the webhook’s tenant. |

* Required

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 201   Created | The webhooks were created successfully. |
| --- | --- |
| 400   Bad Request | The request could not be processed due to invalid or malformed data. Check the request parameters, body format, and required fields before retrying. |
| 401   Unauthorized | The supplied authorization header was invalid or the token scope was not acceptable. Verify your authentication credentials and try again. |
| 403   Forbidden | The request was valid but lacked the necessary permissions. Verify your credentials and permissions before sending the request again. |
| 404   Not Found | The requested resource could not be found on the server. Review the request and try again. |
| 500   Internal Server Error | An unexpected error occurred on the server. Please try again later. |

### Response

## [Header (201)](#header-201)

| Location   string | The URL of the newly created webhook (returned as location if the client uses HTTP/2, since HTTP header names are case-insensitive). The final path segment is the hookId. |
| --- | --- |

### Response

## [Body Structure (201)](#body-structure-201)

Expand all

| hooks   array: object | An array of objects, where each object represents a webhook that was created. |
| --- | --- |
| hookId   string | The ID that uniquely identifies the webhook. |
| tenant   string | The ID of the tenant from which the event originates. |
| callbackUrl   string | The URL to send notifications to when the event is triggered. |
| createdBy   string | The ID of the entity that created the webhook. It can be one of the following: <br>Client ID of an app: If created using a Client Credentials flow (two-legged OAuth).User ID of a user: If created using an Authorization Code flow (three-legged OAuth). |
| event   string | The event type the webhook subscribes to. See [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/) for a full list of events and wildcard patterns. |
| createdDate   string | The date and time when the webhook was created, formatted as an ISO 8601 date/time string. |
| lastUpdatedDate   string | The date and time when the webhook was last modified, formatted as an ISO 8601 date/time string. |
| system   string | The ID of the system the webhook applies to. For example `data` for Data Management. See [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/) for a full list of systems. |
| creatorType   string | Indicates what type of an entity created the webhooks. Possible values: <br>`O2User` - Created by a user through an Authorization Code flow (three-legged OAuth).`Application` - Created by an application using a Client Credentials flow (two-legged OAuth). |
| status   enum:string | Indicates the current state of the webhook. Possible values are <br>`active` - Successfully delivered most recent event notifications.`inactive` - Failed to deliver most recent event notification and has been deactivated.`reactivated` - Previously inactive webhook that has been reactivated. No events have occurred since reactivation.<br>See [Event Delivery Guarantees](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/event-delivery-guarantees/) for more information on how the system deactivates webhooks and subsequently reactivates them. |
| autoReactivateHook   boolean | `true`: Automatically reactivate the webhook if it becomes `inactive`. <br>`false`: (Default) Do not reactivate the webhook if it becomes `inactive`.<br>See [Event Delivery Guarantees](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/event-delivery-guarantees/) for more information on how the webhooks service handles reactivation. |
| hookExpiry   string | The date and time when the webhook will expire, formatted as an ISO 8601 date/time string. A missing or null value indicates that the webhook will never expire. <br>`hookExpiry` is returned only if it was specified when the webhook was created. |
| hookAttribute   object | Contains a JSON object for storing user-defined custom information. The maximum size of this object is less than 1KB. |
| *   object | Contains a user-defined JSON object for storing custom information. The maximum size of this object is less than 1KB. |
| scope   object | Specifies the extent to which the event is monitored. For example, if the scope is set to `folder`, the webhooks service will generate notifications for the specified event occurring in that folder and any subfolders or contained items. |
| folder   string | The URN of the folder the scope is set to. Present only for Data Management events. <br>See [Creating a Webhook and Listening to Data Management Events](../how-to-docs/create-a-hook-data-management.md) for more information. |
| workflow   string | The ID of a Model Derivative workflow the scope is set to. Present only for Model Derivative events. <br>See [Creating a Webhook and Listening to Model Derivative Events](../how-to-docs/create-a-hook-model-derivative.md) for more information. |
| hubId   string | The ID of the hub that contains the entity monitored by this webhook. This field is returned only if it was specified during the webhook’s creation. <br>For BIM 360, a Data Management Hub ID corresponds to an Account ID. For Forma, a Data Management Hub ID corresponds to a Forma Hub ID. To convert either to a Data Management Hub ID, prefix the ID with `b.` For example, a BIM 360 Account ID or Forma Hub ID of `c8b0c73d-3ae9` translates to a Data Management Hub ID of `b.c8b0c73d-3ae9`. |
| projectId   string | The ID of the project that contains the entity monitored by this webhook. This field is returned only if it was specified during the webhook’s creation. <br>BIM 360 and Forma project IDs are different from Data Management project IDs. To convert BIM 360 or Forma Project IDs to Data Management Project IDs, prefix them with `b.` For example, a Project ID of c8b0c73d-3ae9 becomes `b.c8b0c73d-3ae9`. |
| token   string | A secret token that is used to generate a hash signature, which is passed along with notification requests to the callback URL. <br>See the [Secret Token](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/basics/#secret-token) section in API Basics for more information. |
| urn   string | The URN of the webhook. |
| __self__   string | A link to itself. |

## [Example](#example)

This example demonstrates how to create webhooks for all events of the system `data`.

### Request

```
curl -X 'POST'\
     -v 'https://developer.api.autodesk.com/webhooks/v1/systems/data/hooks'\
     -H 'Content-Type: application/json'\
     -H 'authorization: Bearer bNU4P0trbQKNSzxWksLPTzSbbmUz'\
     -d '{
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "scope": {
                 "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            }
      }'

```

Show More

### Response

```
HTTP/1.1 201
Date: Thu, 14 Sep 2017 16:45:05 GMT
Location: https://developer.api.autodesk.com/webhooks/v1/systems/data/hooks
Content-Length: 0
Connection: keep-alive

{
    "hooks": [
        {
            "hookId": "04f1033e-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.version.added",
            "createdDate": "2017-09-19T18:58:16.636+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": false,
            "urn": "urn:adsk.webhooks:events.hook:04f1033e-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.version.added/hooks/04f1033e-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f1092e-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.version.copied",
            "createdDate": "2017-09-19T18:58:16.312+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": false,
            "urn": "urn:adsk.webhooks:events.hook:04f1092e-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.version.copied/hooks/04f1092e-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f10a50-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.version.deleted",
            "createdDate": "2017-09-19T18:58:16.716+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": true,
            "urn": "urn:adsk.webhooks:events.hook:04f10a50-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.version.deleted/hooks/04f10a50-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f10b22-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.version.modified",
            "createdDate": "2017-09-19T18:58:16.121+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": false,
            "urn": "urn:adsk.webhooks:events.hook:04f10b22-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.version.modified/hooks/04f10b22-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f10bea-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.version.moved",
            "createdDate": "2017-09-19T18:58:16.819+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "urn": "urn:adsk.webhooks:events.hook:04f10bea-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.version.moved/hooks/04f10bea-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f10ca8-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.folder.added",
            "createdDate": "2017-09-19T18:58:16.636+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": false,
            "urn": "urn:adsk.webhooks:events.hook:04f10ca8-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.folder.added/hooks/04f10ca8-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f10d70-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.folder.copied",
            "createdDate": "2017-09-19T18:58:16.215+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": true,
            "urn": "urn:adsk.webhooks:events.hook:04f10d70-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.folder.copied/hooks/04f10d70-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f10e2e-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.folder.deleted",
            "createdDate": "2017-09-19T18:58:16.896+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": true,
            "urn": "urn:adsk.webhooks:events.hook:04f10e2e-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.folder.deleted/hooks/04f10e2e-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f112d4-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.folder.modified",
            "createdDate": "2017-09-19T18:58:16.771+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": false,
            "urn": "urn:adsk.webhooks:events.hook:04f112d4-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.folder.modified/hooks/04f112d4-aa58-11e7-abc4-cec278b6b50a"
        },
        {
            "hookId": "04f113d8-aa58-11e7-abc4-cec278b6b50a",
            "tenant": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ",
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "createdBy": "*****",
            "event": "dm.folder.moved",
            "createdDate": "2017-09-19T18:58:16.229+0000",
            "lastUpdatedDate" : "2020-09-14T17:04:10.444+0000",
            "system": "data",
            "creatorType": "O2User",
            "scope": {
                "folder": "urn:adsk.wipprod:fs.folder:co.CHO-BbcmTsigjzymYeRCmQ"
            },
            "status": "active",
            "autoReactivateHook": false,
            "urn": "urn:adsk.webhooks:events.hook:04f113d8-aa58-11e7-abc4-cec278b6b50a",
            "__self__": "/systems/data/events/dm.folder.moved/hooks/04f113d8-aa58-11e7-abc4-cec278b6b50a"
        }
    ]
}

```

Show More
