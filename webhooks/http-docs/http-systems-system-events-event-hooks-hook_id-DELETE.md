# webhooks/v1/systems/{system}/events/{event}/hooks/{hook_id}

Source: https://aps.autodesk.com/en/docs/webhooks/reference/http/systems-system-events-event-hooks-hook_id-DELETE/

---

Delete a Webhook

DELETE

# webhooks/v1/systems/{system}/events/{event}/hooks/{hook_id}

Deletes the webhook specified by its ID.

## [Resource Information](#resource-information)

| Method and URI | DELETE https://developer.api.autodesk.com/webhooks/v1/systems/{system}/events/{event}/hooks/{hook_id} |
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
| Content-Type*   string | The content type of the request. Must be `application/json`. |

* Required

### Request

## [URI Parameters](#uri-parameters)

| system   string | The ID of the system the webhook applies to. For example `data` for Data Management. See [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/) for a full list of supported systems and their IDs. |
| --- | --- |
| event   string | The event type the webhook subscribes to. See [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/) for a full list of events. |
| hook_id   string | The ID of the webhook. |

### Request

## [Query String Parameters](#query-string-parameters)

| region   enum:string | The geographical location (region) of the server the request must be executed on. This also corresponds to the region where Webhook data is stored. It is also the location of the server that will make request to your callback URL. Possible values: <br>`US` - (Default) Data center dedicated to serve the United States region.`EMEA` - Data center dedicated to serve the European Union, Middle East, and Africa regions.`AUS` - Data center dedicated to serve the Australia region.`CAN` - Data center dedicated to serve the Canada region.`DEU` - Data center dedicated to serve the Germany region.`IND` - Data center dedicated to serve the India region.`JPN` - Data center dedicated to serve the Japan region.`GBR` - Data center dedicated to serve the United Kingdom region.<br>**Note:** You can specify the region using three methods: the `region` header, the `x-ads-region` header, and the `region` query parameter. The `region` header takes precedence over the `x-ads-region` header, and the `x-ads-region` header takes precedence over the `region` query parameter. |
| --- | --- |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 204   No Content | The webhook was deleted successfully. |
| --- | --- |
| 400   Bad Request | The request could not be processed due to invalid or malformed data. Check the request parameters, body format, and required fields before retrying. |
| 401   Unauthorized | The supplied authorization header was invalid or the token scope was not acceptable. Verify your authentication credentials and try again. |
| 403   Forbidden | The request was valid but lacked the necessary permissions. Verify your credentials and permissions before sending the request again. |
| 404   Not Found | The requested resource could not be found on the server. Review the request and try again. |
| 500   Internal Server Error | An unexpected error occurred on the server. Please try again later. |

### Response

## [Body Structure (204)](#body-structure-204)

Response for 204 has no body.

## [Example](#example)

This example demonstrates how to delete a specific webhook.

### Request

```
curl -X DELETE\
     -v 'https://developer.api.autodesk.com/webhooks/v1/systems/data/events/dm.version.added/hooks/0f60f6a0-996c-11e7-abf3-51d68cff984c'\
     -H 'Authorization: Bearer bNU4P0trbQKNSzxWksLPTzSbbmUz'

```

### Response

```
HTTP/1.1 204
Date: Fri, 15 Sep 2017 16:26:40 GMT
Content-Length: 0
Connection: keep-alive

```
