# Configuring Your Server

Source: https://aps.autodesk.com/en/docs/webhooks/tutorials/configuring-your-server/

---

# Configuring Your Server

Every webhook needs a callback URL: an address the Webhooks service can send notifications to. This walkthrough shows what your callback server has to do, how to expose a *localhost* server while you develop, and what to settle before you rely on a callback in production.

Prepare your callback server before you create your first webhook, because the callback URL is fixed when the webhook is created. See [Basics](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/basics/) for how webhooks and callbacks fit together.

## [What Your Callback Server Must Do](#what-your-callback-server-must-do)

- Accept an HTTP POST request with a JSON body at the path you register as the callback URL. The Webhooks service sends the event notification as the request body.
- Be reachable from the internet. A `localhost` address is not reachable by the Webhooks service. The request comes from the region the webhook was created in, which you can set with the `region` query string parameter or the `region` or `x-ads-region` header when you create the webhook.
- Respond with a 2xx status code within 7 seconds. A non-2xx response, or no response within 7 seconds, counts as a failed delivery. Acknowledge the callback first, then do your processing, so that the Webhooks service is not waiting on your work.
- Verify the callback signature, if you have set a secret token. See [How to verify payload signature](how-to-verify-payload-signature.md).

Repeated delivery failures deactivate a webhook. For the retry schedule and the rules that set a webhook to `inactive`, see [Event Delivery Guarantees](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/event-delivery-guarantees/).

## [Local Development and Testing](#local-development-and-testing)

To test against a server running on your own machine, expose it with a tunnelling tool such as *ngrok*, and register the public forwarding URL as your callback URL.

### Step 1: Configure *ngrok*

You can find more information about *ngrok* at <https://ngrok.com>.

[Download ngrok](https://ngrok.com/download)

After downloading *ngrok*, expose your *localhost* by running:

```
./ngrok http 5678

```

You should see output like:

```
Session Status                online
Version                       2.2.8
Region                        United States (us)
Web Interface                 http://127.0.0.1:4040
Forwarding                    http://bf067e05.ngrok.io -> localhost:5678
Forwarding                    https://bf067e05.ngrok.io -> localhost:5678

```

Take note of the `*.ngrok.io` forwarding URL. In this case it is `https://bf067e05.ngrok.io`, which forwards to `localhost:5678`.

### Step 2: Run the *localhost* Server

Assuming your callback URL is going to be `https://bf067e05.ngrok.io/callback`, your local server must listen for `POST` requests at the `/callback` path on port `5678`.

Here is an example of a *localhost* server in `golang`:

```
package main

import (
  "fmt"
  "io/ioutil"
  "log"
  "net/http"
)

const PORT = 5678

func callbackHandler(w http.ResponseWriter, req *http.Request) {
  body, _ := ioutil.ReadAll(req.Body)
  fmt.Printf("Payload \n %s", body)
}

func main() {
  http.HandleFunc("/callback", callbackHandler)
  log.Fatal(http.ListenAndServe(fmt.Sprintf(":%v", PORT), nil))
}

```

Show More

Alternatively, you can learn more about [Sinatra](http://www.sinatrarb.com) and find a [Sinatra application here](https://github.com/github/platform-samples/tree/master/hooks/ruby/configuring-your-server). Or you can create the server in any language or tool of your choice.

Then run your *localhost* server.

### Step 3: Create a Webhook That Points at It

You now have `http://localhost:5678/callback` running locally, reachable from the internet as `https://bf067e05.ngrok.io/callback`. Use the forwarding URL as the `callbackUrl` when you create the webhook, as shown in the walkthrough for your service, for example [Creating a Webhook (Data Management)](create-a-hook-data-management.md).

Trigger the event in the Autodesk service, and the payload appears in the output of your local server.

## [Moving to Production](#moving-to-production)

A tunnelled *localhost* server is for development. Before you depend on callbacks in production, settle the following:

- Register a stable URL that you control. A webhook’s callback URL cannot be changed after the webhook is created. The [Update a Webhook](../http-docs/http-systems-system-events-event-hooks-hook_id-PATCH.md) operation can change the status, filter, hook attribute, and hook expiry only. To move a subscription to a different URL, delete the webhook and create a new one with the new callback URL.
- Set a secret token and verify every callback. Your callback URL is reachable by anyone. A secret token lets your server confirm that a callback came from the Webhooks service. See [How to verify payload signature](how-to-verify-payload-signature.md).
- Acknowledge first, process afterwards. The 7-second response window applies in production as well, so queue the work rather than doing it inside the callback request.
- Expect a repeat.** The Webhooks service guarantees at-least-once delivery, so the same event can arrive more than once. Each delivery carries an `x-adsk-delivery-id` header, which you can log to identify a specific delivery. For this and the other headers that accompany a delivery, see [Webhooks API format changes: event delivery request headers](https://aps.autodesk.com/blog/webhooks-api-format-changes-event-delivery-request-headers).
- Create the webhook in the region you intend to serve. The region of the webhook determines where the data is stored and which server calls your callback URL. See [GDPR Compliance](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/gdpr/).

## [Next Steps](#next-steps)

- Create your first webhook. Follow the walkthrough for your service in the [How-to Guide](https://aps.autodesk.com/en/docs/webhooks/v1/tutorials/).
- Secure your callback. See [How to Verify Payload Signature](how-to-verify-payload-signature.md).
- Understand delivery and retries. See [Event Delivery Guarantees](https://aps.autodesk.com/en/docs/webhooks/v1/developers_guide/event-delivery-guarantees/).
- Check on your webhooks. See [Retrieve a List of Webhooks](retrieve-list-of-hooks.md).
