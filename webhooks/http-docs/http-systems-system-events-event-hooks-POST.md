# webhooks/v1/systems/{system}/events/{event}/hooks

Source: https://aps.autodesk.com/en/docs/webhooks/reference/http/systems-system-events-event-hooks-POST/

---

Create a Webhook for an Event

POST

# webhooks/v1/systems/{system}/events/{event}/hooks

Adds a new webhook to receive notifications of the occurrence of a specified event for the specified system.

## [Resource Information](#resource-information)

| Method and URI | POST https://developer.api.autodesk.com/webhooks/v1/systems/{system}/events/{event}/hooks |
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
| event   string | The event type the webhook subscribes to. See [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/) for a full list of events. |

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

| 201   Created | The webhook was created successfully. |
| --- | --- |
| 400   Bad Request | The request could not be processed due to invalid or malformed data. Check the request parameters, body format, and required fields before retrying. |
| 401   Unauthorized | The supplied authorization header was invalid or the token scope was not acceptable. Verify your authentication credentials and try again. |
| 403   Forbidden | The request was valid but lacked the necessary permissions. Verify your credentials and permissions before sending the request again. |
| 404   Not Found | The requested resource could not be found on the server. Review the request and try again. |
| 409   Conflict | A webhook already exists for the specified event and system, and the API returns the message Failed to save duplicate webhooks scope. Update the existing webhook instead, or delete it before creating a new one with the same parameters. |
| 500   Internal Server Error | An unexpected error occurred on the server. Please try again later. |

### Response

## [Header (201)](#header-201)

| Location   string | The URL of the newly created webhook (returned as location if the client uses HTTP/2, since HTTP header names are case-insensitive). The final path segment is the hookId. |
| --- | --- |

### Response

## [Body Structure (201)](#body-structure-201)

Response for 201 has no body.

## [Example](#example)

This example demonstrates how to create a webhook for the `dm.version.added` event.

### Request

```
curl -X 'POST'\
     -v 'https://developer.api.autodesk.com/webhooks/v1/systems/data/events/dm.version.added/hooks'\
     -H 'Content-Type: application/json'\
     -H 'authorization: Bearer bNU4P0trbQKNSzxWksLPTzSbbmUz'\
     -d '{
            "callbackUrl": "http://bf067e05.ngrok.io/callback",
            "autoReactivateHook": false,
            "scope": {
                 "folder": "urn:adsk.wipprod:fs.folder:co.wT5lCWlXSKeo3razOfHJAw"
            },
            "hookAttribute": {
                 /* Custom metadata */
                 "myfoo": 33,
                 "projectId": "someURN",
                 "myobject": {
                      "nested": true
                 }
            },
            "hookExpiry": "2017-09-21T17:04:10.444Z"
      }'

```

Show More

### Response

```
HTTP/1.1 201
Date: Thu, 14 Sep 2017 16:45:05 GMT
Location: https://developer.api.autodesk.com/webhooks/v1/systems/data/events/dm.version.added/hooks/0f60f6a0-996c-11e7-abf3-51d68cff984c
Content-Length: 0
Connection: keep-alive

```
