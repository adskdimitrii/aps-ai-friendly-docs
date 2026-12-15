# Creating a Webhook (Cost Management)

Source: https://aps.autodesk.com/en/docs/webhooks/tutorials/create-a-hook-cost-management/

---

# Creating a Webhook (Cost Management)

This walkthrough demonstrates how to create a webhook that notifies your app when a Forma or BIM 360 Cost Management event occurs in a project, such as a budget being created or a contract changing status, so your app can react without polling. The steps include selecting an event type, finding your project ID to use as the webhook scope, preparing the callback, creating and verifying the webhook, testing the webhook, and verifying callback authenticity.

For more details about the Cost Management API, see the [Cost Management Field Guide](https://aps.autodesk.com/en/docs/bim360/v1/overview/field-guide/cost-management/).

## [Before You Begin](#before-you-begin)

- [Register an app](https://aps.autodesk.com/myapps) and select both the Cost Management API and the Webhooks API.
- Acquire an access token with the `data:read` scope for all Webhooks requests, and the `data:create` scope to create a webhook. For choosing and acquiring an access token, see [Authentication for Webhooks](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/authentication/).
- Have access to the Cost Management project whose events you want to subscribe to.

## [Step 1: Select an Event Type](#step-1-select-an-event-type)

Cost Management events belong to the `autodesk.construction.cost` system.

Cost Management event names include a version number, for example `budget.created-1.0`. The full list is on the [Cost Management Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/cost_management_events/) page, which covers budgets, budget payments, contracts, main contracts and their items, change order requests, owner and prime change orders, cost payments, expenses and expense items, schedules of value, segment values, and requests for quote.

Two things about these events are worth knowing before you choose one:

- Some `updated` events fire only on specific field changes. For example, `budget.updated-1.0` is sent only when `code`, `quantity`, or `unitPrice` changes, and `contract.updated-1.0` only when `status` or `locked` changes. Check the event’s row on the Cost Management Events page so you do not wait for a notification that will not arrive.
- You can cover several events with one webhook using the asterisk (`*`) wildcard, which matches zero or more characters. For example, `budget.*-1.0` matches `budget.created-1.0`, `budget.updated-1.0`, and `budget.deleted-1.0`. See [Supported Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/).

In this walkthrough, assume that you want to subscribe to `budget.created-1.0`, which is sent when a budget is created.

## [Step 2: Find Your Project ID](#step-2-find-your-project-id)

The scope of a Cost Management webhook is the project ID, which is used as the project-level scope.

Retrieve the project, or container, ID for your project as described in the [Retrieve project ID](../../acc/how-to-docs/cost-retrieve-cost-container-id.md) walkthrough.

## [Step 3: Prepare the Callback](#step-3-prepare-the-callback)

The Webhooks service delivers each notification as an HTTP POST request to your callback URL. The URL must be reachable from the internet and must acknowledge the request quickly.

See [Configuring Your Server](configuring-your-server.md) for what your callback has to do and how to expose a local server while developing.

## [Step 4: Create the Webhook](#step-4-create-the-webhook)

Create the webhook before the activity you want to hear about takes place. A webhook receives only events that occur while it can deliver, so it does not receive events from before it existed.

Create the webhook by calling [POST systems/:system/events/:event/hooks](../http-docs/http-systems-system-events-event-hooks-POST.md).

Set `callbackUrl` to the callback URL you prepared in Step 3, and set `scope` to `{"project": "<your project ID>"}` using the value you found in Step 2. `project` is the scope name for Cost Management events.

Optional fields such as `hookAttribute` and `filter` are described in the [Webhooks Field Guide](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/field-guide/) and [Callback Filtering](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/callback-filtering/).

If your data is not in the default `US` region, specify the region on the request. See [Regionalization and Data Residency](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/regionalization/).

### Request

```
curl -X 'POST' \
     -v 'https://developer.api.autodesk.com/webhooks/v1/systems/autodesk.construction.cost/events/budget.created-1.0/hooks' \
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
Location: https://developer.api.autodesk.com/webhooks/v1/systems/autodesk.construction.cost/events/budget.created-1.0/hooks/0f60f6a0-996c-11e7-abf3-51d68cff984c
Content-Length: 0

```

Note the `Location` value (returned as `location` if your connection uses HTTP/2). Its final path segment is the `hookId`. You can use the `hookId` together with the system and event to retrieve, update, or delete the webhook.

If the request returns `401` or `403`, check your access token, its type, and its scopes, and confirm you have access to the project. See [Authentication for Webhooks](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/authentication/).

If the request returns `400`, confirm you are using `project` as the scope name, that the project ID is the value from Step 2, and that the event name includes its version suffix, such as `-1.0`.

If the request returns `409`, a webhook already exists for that callback URL, scope, and event. Retrieve your webhooks before creating another.

If the request returns `429`, you have exceeded a rate limit. Wait, then retry. See [Rate Limits and Quotas](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/rate-limits/).

## [Step 5: Verify the Webhook](#step-5-verify-the-webhook)

Confirm the webhook exists and is configured as you intended.

### Request

```
curl -v 'https://developer.api.autodesk.com/webhooks/v1/hooks' \
     -H 'authorization: Bearer <ACCESS_TOKEN>'

```

### Response

In the entry for your new webhook, check that `status` is `active`, `system` is `autodesk.construction.cost`, `event` is the event you chose, `scope` holds your project ID, and `callbackUrl` is correct. See [Retrieve a List of Webhooks](retrieve-list-of-hooks.md).

If the webhook is not in the list, you may be listing against a different region than the one you created it in. See [Regionalization and Data Residency](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/regionalization/).

## [Step 6: Test the Webhook](#step-6-test-the-webhook)

Trigger the event by performing the corresponding action in the project. For `budget.created-1.0`, create a budget in the Cost Management project whose ID you used as the scope.

Your callback URL then receives a POST request describing what happened. For the payload of the event you subscribed to, see its page under [Cost Management Events](https://aps.autodesk.com/en/docs/webhooks/v1/reference/events/cost_management_events/).

If you subscribed to an `updated` event and no callback arrives, check whether the field you changed is one of the fields that event is sent for. See Step 1. Otherwise, confirm the webhook existed and was `active` when the action occurred and that the activity is in the project you used as the scope. For more information about diagnosing callback delivery problems, see [Monitoring and Troubleshooting](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/monitoring-and-troubleshooting/).

If the action happened but no callback arrived for another reason, confirm the webhook existed and was `active` when the action occurred, and that the activity is in the project in the scope.

If deliveries keep failing, the webhook becomes `inactive`. Fix the callback, then reactivate it. See [Event Delivery Guarantees](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/event-delivery-guarantees/).

If the Cost Management behavior itself is unexpected, see the [Cost Management Field Guide](https://aps.autodesk.com/en/docs/bim360/v1/overview/field-guide/cost-management/).

## [Step 7: Verify Callback Authenticity](#step-7-verify-callback-authenticity)

Your callback URL is reachable by anyone, so verify that a callback genuinely came from the Webhooks service before acting on it.

The access token and the secret token serve different purposes:

- The access token authorizes the calls your app makes to create and manage webhooks.
- The secret token you set is used to sign each callback, so your server can check it.

The access token is not sent with the callback.

See [How to Verify Payload Signature](how-to-verify-payload-signature.md).
