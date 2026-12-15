# APS Webhooks Friendly Docs

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

### Creating webhooks (how-to guides, 6 files)
Step-by-step guides for creating a hook for each supported service. Each covers the system and event names, the request payload, and the callback URL.
- [Create a hook for Data Management](how-to-docs/create-a-hook-data-management.md)
- [Create a hook for Model Derivative](how-to-docs/create-a-hook-model-derivative.md)
- [Create a hook for Issues](how-to-docs/create-a-hook-issues.md)
- [Create a hook for Cost Management](how-to-docs/create-a-hook-cost-management.md)
- [Create a hook for Reviews](how-to-docs/create-a-hook-reviews.md)
- [Create a hook for BuildingConnected](how-to-docs/create-a-hook-buildingconnected.md)

### Managing and securing hooks (how-to guides, 4 files)
Guides for listing, deleting, and securing webhooks, and for setting up the receiving server.
- [Retrieve a list of hooks](how-to-docs/retrieve-list-of-hooks.md)
- [Delete a hook](how-to-docs/delete-a-hook.md)
- [Configure your server](how-to-docs/configuring-your-server.md)
- [Verify the payload signature](how-to-docs/how-to-verify-payload-signature.md)

### Integrations (how-to guide, 1 file)
- [Use webhooks with Microsoft Power Automate](how-to-docs/use-webhooks-with-microsoft-power-automate.md)

### Hook endpoints: system and event scoped (HTTP reference, 7 files)
Endpoints for creating, listing, reading, updating, and deleting hooks. They are scoped to a system, or to a system and an event.
- [GET /systems/{system}/hooks](http-docs/http-systems-system-hooks-GET.md)
- [POST /systems/{system}/hooks](http-docs/http-systems-system-hooks-POST.md)
- [GET /systems/{system}/events/{event}/hooks](http-docs/http-systems-system-events-event-hooks-GET.md)
- [POST /systems/{system}/events/{event}/hooks](http-docs/http-systems-system-events-event-hooks-POST.md)
- [GET /systems/{system}/events/{event}/hooks/{hook_id}](http-docs/http-systems-system-events-event-hooks-hook_id-GET.md)
- [PATCH /systems/{system}/events/{event}/hooks/{hook_id}](http-docs/http-systems-system-events-event-hooks-hook_id-PATCH.md)
- [DELETE /systems/{system}/events/{event}/hooks/{hook_id}](http-docs/http-systems-system-events-event-hooks-hook_id-DELETE.md)

### Hook endpoints: app and account-wide listing (HTTP reference, 2 files)
- [GET /hooks](http-docs/http-hooks-GET.md): list all hooks the caller can access.
- [GET /app/hooks](http-docs/http-app-hooks-GET.md): list hooks registered for the app.

### Secret tokens (HTTP reference, 3 files)
Endpoints for managing the secret token used to sign webhook payloads.
- [POST /tokens](http-docs/http-tokens-POST.md): create a token.
- [PUT /tokens/me](http-docs/http-tokens-me-PUT.md): update a token.
- [DELETE /tokens/me](http-docs/http-tokens-me-DELETE.md): delete a token.
<!-- GENERATED:CONTENT_SUMMARY:END -->

## Source

Autodesk APS Webhooks docs:
- https://aps.autodesk.com/en/docs/webhooks/v1/tutorials/
- https://aps.autodesk.com/en/docs/webhooks/v1/reference/http/
