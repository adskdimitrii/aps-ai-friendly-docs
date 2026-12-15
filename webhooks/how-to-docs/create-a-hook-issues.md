# Creating a Webhook (Forma Issues)

Source: https://aps.autodesk.com/en/docs/webhooks/tutorials/create-a-hook-issues/

---

# Creating a Webhook (Forma Issues)

This walkthrough demonstrates how to create a webhook that notifies your app when a [Forma Issue event](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/issues_events/) occurs in a project. The steps include selecting an event type, finding the project ID to use as the webhook scope, preparing the callback, creating and verifying the webhook, testing the webhook, and verifying callback authenticity.

For more details about the Forma Issues API, see the [Issues API Field Guide](https://aps.autodesk.com/en/docs/acc/v1/overview/field-guide/issues/).

## [Before You Begin](#before-you-begin)

- [Register an app](https://aps.autodesk.com/myapps) and select both the Forma Issues API and the Webhooks API.
- Acquire a [3-legged OAuth token](../../oauth/how-to-docs/get-3-legged-token.md) with `data:read` and `data:create` scopes. For more information about choosing and acquiring an access token, see [Authentication for Webhooks](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/authentication/).
- Verify that you have **Project Admin** permissions for the relevant project. Only users with Project Admin permissions can successfully create webhooks for Forma Issues.

## [Step 1: Select an Event Type](#step-1-select-an-event-type)

Forma Issue events belong to the `autodesk.construction.issues` system and are scoped by project. One webhook covers the selected event for one project.

The Webhooks service supports the following Forma Issue events:

| Event | Trigger |
| --- | --- |
| `issue.created-1.0` | When an issue is created. |
| `issue.updated-1.0` | When an issue is updated. |
| `issue.deleted-1.0` | When an issue is deleted. |
| `issue.restored-1.0` | When an issue is restored. |
| `issue.unlinked-1.0` | When an issue is unlinked from a placement. |

All Forma Issues events apply to both placement and non-placement issues, except `issue.unlinked-1.0`, which applies only to placement issues.

Note that placement issues are currently read-only in the Issues API. You can retrieve them using [GET issues](../../acc/http-docs/http-issues-issues-GET.md), but you cannot create or update them using the API. Therefore, you cannot use the Issues API alone to trigger a placement-issue event.

You can specify multiple event types by using the asterisk (`*`) wildcard, which matches zero or more characters in the event name. For example:

- `issue.*` matches all issue events.
- `*` matches all events in the system.

For more information about event types and wildcards, see [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/).

In this walkthrough, assume that you want to subscribe to the `issue.created-1.0` event.

## [Step 2: Find the Project ID](#step-2-find-the-project-id)

The scope of a Forma Issues webhook is the project ID.

To find it, see the [Retrieve Project ID](../../acc/how-to-docs/getting-started-retrieve-account-and-project-id.md) tutorial.

For more information about webhook scopes, see the [Webhooks Field Guide](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/field-guide/).

## [Step 3: Prepare the Callback](#step-3-prepare-the-callback)

The Webhooks service delivers each notification as an HTTP POST request to your callback URL. The URL must be reachable by the Webhooks service and must acknowledge the request.

For information about callback requirements and how to expose a local server while developing, see [Configuring Your Server](configuring-your-server.md).

## [Step 4: Create the Webhook](#step-4-create-the-webhook)

Create the webhook before the event you want to monitor occurs. A webhook receives only events that occur after it has been created and while it can deliver notifications.

Create the webhook by calling [POST systems/:system/events/:event/hooks](../http-docs/http-systems-system-events-event-hooks-POST.md).

Set `callbackUrl` to the callback URL you prepared in Step 3, and set `scope.project` to the project ID you found in Step 2.

Two optional properties are useful in some workflows:

- `hookAttribute` lets you include a JSON object of your own in every callback. You can use it to provide context that the event payload does not include, such as the project ID or an identifier used by your application. For more information, see the [Webhooks Field Guide](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/field-guide/).
- `filter` limits the callbacks you receive based on values in the callback payload. Specify a JSONPath expression in this property. For more information, see [Callback Filtering](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/callback-filtering/).

If your data is not in the default `US` region, specify the relevant region when making the request. For more information, see [Regionalization and Data Residency](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/regionalization/).

### Request

```
curl -X 'POST' \
     -v 'https://developer.api.autodesk.com/webhooks/v1/systems/autodesk.construction.issues/events/issue.created-1.0/hooks' \
     -H 'Content-Type: application/json' \
     -H 'authorization: Bearer <ACCESS_TOKEN>' \
     -d '{
           "callbackUrl": "https://myapp.example.com/callback",
           "scope": {
             "project": "d6a37470-0539-40eb-89ff-9aeb8680066d"
           }
         }'

```

Show More

### Response

A successful request returns `201` with an empty body and a `Location` header (or `location` if your connection uses HTTP/2):

```
HTTP/1.1 201
Location: https://developer.api.autodesk.com/webhooks/v1/systems/autodesk.construction.issues/events/issue.created-1.0/hooks/0f60f6a0-996c-11e7-abf3-51d68cff984c
Content-Length: 0

```

Note the `Location` value (returned as `location` if your connection uses HTTP/2). Its final path segment is the `hookId`. You can use the `hookId` together with the system and event to retrieve, update, or delete the webhook.

If the request returns `401` or `403`, verify that the signed-in user has Project Admin permissions for the project and that you are using the required access token type and scopes. See [Authentication for Webhooks](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/authentication/).

If the request returns `400`, verify that:

- `project` is specified as the scope name.
- The scope value is the project ID you found in Step 2.
- The event name includes its version suffix, such as `-1.0`.

If the request returns `409`, a webhook already exists for the same callback URL, scope, and event. Retrieve your existing webhooks before creating another.

## [Step 5: Verify the Webhook](#step-5-verify-the-webhook)

Verify that the webhook exists and is configured as intended by retrieving your webhooks.

### Request

```
curl -v 'https://developer.api.autodesk.com/webhooks/v1/hooks' \
     -H 'authorization: Bearer <ACCESS_TOKEN>'

```

The response contains the webhooks visible to the access token holder.

In the response, find the webhook you created and verify that:

- `status` is `active`.
- `system` is `autodesk.construction.issues`.
- `event` is the event you selected in Step 1.
- `scope` contains the project ID you found in Step 2.
- `callbackUrl` is the callback URL you prepared in Step 3.

For more information about retrieving webhooks, see [Retrieve a List of Webhooks](retrieve-list-of-hooks.md).

If the webhook does not appear in the response, verify that you are retrieving webhooks from the same region in which the webhook was created. See [Regionalization and Data Residency](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/regionalization/).

For more information about webhook status and diagnosing delivery problems, see [Monitoring and Troubleshooting](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/monitoring-and-troubleshooting/).

## [Step 6: Test the Webhook](#step-6-test-the-webhook)

Trigger the event you selected in Step 1 by performing the corresponding action in the project.

For example, if you subscribed to `issue.created-1.0`, create an issue in the project whose ID you used as the webhook scope. You can create the issue in the product or through the Issues API.

Your configured `callbackUrl` should receive a POST request describing the event.

For information about the callback payload for each Forma Issue event, see [Forma Issue Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/issues_events/).

If the callback does not arrive, verify that the webhook was active when the event occurred and that the issue is in the project specified in the webhook scope. If you subscribed to `issue.unlinked-1.0`, verify that the event involved a placement issue.

For more information about diagnosing callback delivery problems, see [Monitoring and Troubleshooting](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/monitoring-and-troubleshooting/).

If the issue behavior itself is unexpected, see the [Issues API Field Guide](https://aps.autodesk.com/en/docs/acc/v1/overview/field-guide/issues/).

## [Step 7: Verify Callback Authenticity](#step-7-verify-callback-authenticity)

Before acting on a callback, verify that it was sent by the Webhooks service.

The OAuth access token and the Webhooks secret token serve different purposes:

- The OAuth access token authorizes requests your application makes to create and manage webhooks.
- The Webhooks secret token is used to sign callback payloads so that your application can verify their authenticity.

The OAuth access token is not sent with the callback.

For instructions on verifying callback signatures, see [How to Verify Payload Signature](how-to-verify-payload-signature.md).
