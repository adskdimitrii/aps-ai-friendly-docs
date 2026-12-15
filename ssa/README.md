# APS SSA (Secure Service Accounts) Friendly Docs

Documentation for the Secure Service Accounts (SSA) API, which allows applications to authenticate as a service identity rather than on behalf of a user.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The `ssa` domain covers Secure Service Accounts (SSA) in Autodesk Platform Services. It has 25 files: 10 developer guides, 10 HTTP API references and 5 tutorials.

### Getting started tutorials (5 files)
Step-by-step walkthrough for setting up an SSA and using it to get a 3-legged token.
- [Before you begin](tutorials-docs/getting-started-with-ssa-before-you-begin.md): prerequisites
- [Task 1: Create an SSA](tutorials-docs/getting-started-with-ssa-task1-create-an-ssa.md)
- [Task 2: Provision the SSA to a hub](tutorials-docs/getting-started-with-ssa-task2-provision-the-ssa-to-a-hub.md)
- [Task 3: Generate a 3-legged access token](tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md)
- [Service account management](tutorials-docs/service-account-management.md): ongoing management of service accounts

### Service account lifecycle (HTTP API, 6 files)
Create, read, enable and delete service accounts.
- [POST create service account](http-docs/http-ssa-create-service-account-POST.md)
- [GET service accounts](http-docs/http-ssa-get-service-accounts-GET.md): list accounts
- [GET service account](http-docs/http-ssa-get-service-account-GET.md): get one account
- [PATCH enable service account](http-docs/http-ssa-enable-service-account-PATCH.md)
- [DELETE service account](http-docs/http-ssa-delete-service-account-DELETE.md)

### Key management (HTTP API, 4 files)
Create, list, enable or disable, and delete the private keys tied to a service account.
- [POST create service account key](http-docs/http-ssa-create-service-account-key-POST.md)
- [GET private keys](http-docs/http-ssa-get-private-keys-GET.md)
- [PATCH enable/disable key](http-docs/http-ssa-enable-disable-key-PATCH.md)
- [DELETE key](http-docs/http-ssa-delete-key-DELETE.md)

### Token exchange (HTTP API, 1 file)
- [POST exchange JWT assertion](http-docs/http-ssa-exchange-jwt-assertion-POST.md): exchange a signed JWT assertion for an access token
- Background: [JWT assertions](developers-guide-docs/jwt-assertions.md)

Note: the lifecycle section lists 5 endpoints and the key section lists 4. The enable/disable key endpoint is counted with keys. The 10th HTTP file is the token exchange endpoint.

### Concepts and overview (developer guides, 4 files)
- [Overview](developers-guide-docs/overview.md): what SSA is and when to use it
- [API basics](developers-guide-docs/api-basics.md)
- [Best practices](developers-guide-docs/best-practices.md)
- [Tenant isolation for ISV integrations](developers-guide-docs/tenant-isolation-for-isv-integrations.md)

### Rate limits (developer guides, 2 files)
- [APS rate limits](developers-guide-docs/rate-limits-aps-rate-limits.md)
- [SSA rate limits](developers-guide-docs/rate-limits-ssa-rate-limits.md)

### Troubleshooting (developer guides, 3 files)
- [Error handling](developers-guide-docs/error-handling.md)
- [FAQ](developers-guide-docs/faq.md)
- [Known issues](developers-guide-docs/known-issues.md)

### Quick navigation
- **New to SSA:** start with [Overview](developers-guide-docs/overview.md), then the [getting started tutorials](tutorials-docs/getting-started-with-ssa-before-you-begin.md).
- **Authenticating:** see [JWT assertions](developers-guide-docs/jwt-assertions.md) and [POST exchange JWT assertion](http-docs/http-ssa-exchange-jwt-assertion-POST.md).
- **Managing keys:** see the key management endpoints above.
- **Hitting errors or limits:** see [Error handling](developers-guide-docs/error-handling.md) and [SSA rate limits](developers-guide-docs/rate-limits-ssa-rate-limits.md).
<!-- GENERATED:CONTENT_SUMMARY:END -->
