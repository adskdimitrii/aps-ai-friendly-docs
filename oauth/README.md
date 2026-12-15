# APS OAuth Friendly Docs

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The `oauth` domain covers Autodesk Platform Services (APS) authentication and authorization: app setup, token flows (2-legged, 3-legged, PKCE, OpenID), scopes, rate limits, and the HTTP endpoints behind them. It has 26 files in 3 subdirectories.

### Getting started and app concepts (about 6 files)
Conceptual guides on how APS authentication works and which app type to choose.
- [Overview](developers-guide-docs/overview.md): introduction to APS authentication.
- [Basics](developers-guide-docs/basics.md): core OAuth concepts.
- [Field guide](developers-guide-docs/field-guide.md): practical guidance for choosing flows.
- [App types](developers-guide-docs/App-types-App-types.md): comparison of app types.
- [Machine-to-machine apps](developers-guide-docs/App-types-Machine-to-machine.md)
- [Native apps](developers-guide-docs/App-types-native.md)
- [Traditional web apps](developers-guide-docs/App-types-traditionalweb.md)

### Scopes, security and errors (about 3 files)
- [Scopes](developers-guide-docs/scopes.md): the scopes that control what an access token can do.
- [Asymmetric encryption](developers-guide-docs/asymmetric-encryption.md): RS256-signed tokens and the public keys used to verify them.
- [Error handling](developers-guide-docs/error_handling.md): common OAuth error responses and how to resolve them.

### Rate limiting (2 files)
- [OAuth rate limits](developers-guide-docs/rate-limiting-oauth-rate-limits.md)
- [Forge rate limits](developers-guide-docs/rate-limiting-forge-rate-limits.md)

### Tutorials: app creation and tokens (7 files)
Step-by-step how-to guides.
- [Create an app](how-to-docs/create-app.md): register an app and get credentials.
- [Get a 2-legged token](how-to-docs/get-2-legged-token.md): app-only authentication.
- [Get a 3-legged token](how-to-docs/get-3-legged-token.md): user-authorized access via the authorization code flow.
- [Get a 3-legged token with PKCE](how-to-docs/get-3-legged-token-pkce-get-3-legged-token-pkce.md): for public clients such as native and single-page apps.
- [Get a 3-legged token with PKCE (private client)](how-to-docs/get-3-legged-token-pkce-get-3-legged-token-pkce-private.md)
- [Code challenge](how-to-docs/code-challenge.md): generate the PKCE code verifier and challenge.
- [Get an ID token](how-to-docs/get-ID-token.md): OpenID Connect identity tokens.

### HTTP endpoint reference (7 files)
One file per OAuth endpoint.
- [GET /authorize](http-docs/http-authorize-GET.md): start the 3-legged authorization flow.
- [POST /token](http-docs/http-gettoken-POST.md): get or refresh access tokens.
- [POST /introspect](http-docs/http-introspect-POST.md): check whether a token is active and what it grants.
- [POST /revoke](http-docs/http-revoke-POST.md): revoke access or refresh tokens.
- [GET /logout](http-docs/http-logout-GET.md): end the user's session.
- [GET /keys](http-docs/http-asymmetrickeys-GET.md): public keys (JWKS) for token verification.
- [GET OpenID configuration](http-docs/http-openid-GET.md): OpenID Connect discovery document.

### Where to look
- To choose an app type or flow, start with [Overview](developers-guide-docs/overview.md) and [App types](developers-guide-docs/App-types-App-types.md).
- For working token flows, see `how-to-docs/`.
- For request and response parameters, see `http-docs/`.
- For errors, scopes and limits, see `developers-guide-docs/`.
<!-- GENERATED:CONTENT_SUMMARY:END -->
