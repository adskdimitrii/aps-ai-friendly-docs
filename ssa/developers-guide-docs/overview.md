# About the Secure Service Account API

Source: https://aps.autodesk.com/en/docs/ssa/developers_guide/overview/

---

# About the Secure Service Account API

When applications need to authenticate and access cloud services automatically—without user intervention or embedded credentials—they require specialized identity management. This functionality goes by different names across platforms:

- **Non-human identities** or **non-human users** (general terminology)
- **Application Managed Service** accounts (enterprise systems)
- **Service accounts** (Google Cloud, general usage)
- **Managed identities** or **service principals** (Microsoft Azure)
- **IAM roles for applications** (AWS)

Autodesk Platform Services provides this capability through the **Secure Service Account API (SSA)**. SSA allows applications to securely authenticate using secure service accounts instead of requiring a user to sign in. This API ensures the security of digital assets, enables automation, and offer robust access controls through fine-grained permissions.

SSAs use a private key to generate a JWT, which is then exchanged for a three-legged access token. This token can then be used to interact with other Autodesk Platform Services (APS) APIs securely.

The SSA API enables:

- A simple and secure server-to-server mechanism to automate existing three-legged access token workflows
- Creation and management of service accounts and RSA key pairs
- Exchange a secure JWT for a user-context three-legged access token

Client ID and SSA API usage are the app’s unique identifiers used in the OAuth flow. All API activity performed by an SSA is linked to its associated Client ID. If multiple SSA accounts are created under a single Client ID, then all their API usage is aggregated and attributed to that Client ID.

## [Common uses](#common-uses)

With the Secure Service Account API, applications can authenticate automatically without human intervention, achieving secure interactions and data transfers through APIs between clients and servers connected over public networks.

- **Enhanced Security**: By creating service accounts bound to specific applications, SSAs reduce the risk of unauthorized access and overexposure of project data.
- **Refined Access Control**: SSAs offer fine-grained control over access permissions, ensuring that applications only access the resources they need.
- **Improved User Experience**: Customers can confidently integrate third-party applications without compromising security, reducing the need to decline integrations or remove existing ones.
- **Seamless Automation**: SSAs enable applications to perform automated tasks without human interference, streamlining workflows and increasing efficiency.
- **Third-Party Application Support**: SSAs allow third-party applications to interact securely within the Autodesk ecosystem, facilitating more robust and secure integrations.
- **Sign in**: The Secure Service Account never needs to sign in, and can never “lose” their refresh token.

## [Supported APIs and Integrations](#supported-apis-and-integrations)

SSA provides comprehensive support for Autodesk Platform Services APIs:

- **Forma Build Module APIs**: Complete support for all Forma Build modules including Sheets, Costs, and Forms APIs.

- **Forma/BIM 360 APIs**: Full support for three-legged Forma APIs including BIM 360 Docs, Forma Data Management, Cost, Build, Issues, Forms, and more.

- **Revit Cloud Worksharing (RCW)**: Full compatibility with Revit Cloud Worksharing models through the RCM API.
    **Note:** A license of either BIM Collaborate (READ) or BIM Collaborate Pro (READ/WRITE) is required to access RCW Models when using the RCM API with an SSA user. Additionally, the SSA user must be assigned “view+download” permissions to the folder where the model is located. For full details and workarounds, see [Revit Cloud Worksharing](known-issues.md#revit-cloud-worksharing/) in Known Issues.

- **Autodesk App Store**: SSAs work seamlessly with applications published on the Autodesk App Store. During the app publishing process, provide the same Client ID associated with your service account.

## [Behavior notes](#behavior-notes)

- **Application Identity Management:** SSAs represent applications or services rather than individual users, enabling automated workflows to operate without human sign-in requirements.
- **Multiple SSAs per Application:** A single Client ID can have multiple SSAs, each with isolated access permissions and specific role assignments for different services.
- **SSA Limits:** Each Client ID has a default limit of 10 SSAs. To request a higher limit, see [SSA account limit](known-issues.md#ssa-account-limit/) in Known Issues.
- **SSA Inactivity Policy:** SSAs that remain idle for 12 consecutive months are subject to deactivation and subsequent removal.
- **Two-Legged Token Restrictions:** Data Management and Admin APIs accept both two-legged and three-legged access tokens by default. Client IDs can be restricted to only three-legged access tokens (SSA access) for enhanced security. Submit a request through [Get Help](https://aps.autodesk.com/get-help) on the APS portal (active [Autodesk Developer Network (ADN)](https://aps.autodesk.com/developer/overview/autodesk-developer-network-membership) membership required). Your request must include:
  * The Client ID
  * Proof of ownership using one of these methods:
    + The email address on file for your APS app
    + Confirmation from your Autodesk Customer Success Manager (CSM) via Enterprise Business Agreement (EBA)
    + Involvement of an Autodesk Technical Solution Expert (TSE)
- **App Store Integration**: SSAs are fully compatible with applications published on the Autodesk App Store, enabling secure automated workflows for marketplace applications.

## [Known issues](#known-issues)

A handful of APIs and behaviors have current limitations when used with Secure Service Accounts. The most common ones to be aware of before you start building:

- **Forma Build entitlements** — Sheets, Forms, Issues, Photos, and Review APIs each require an explicit Build subscription or license on the SSA robot, and the rules differ across modules.
- **Unsupported APIs** — Fusion Hubs and the Forma Beta HTTP API are not yet supported for SSA.
- **Token type confusion** — SSA calls often fail because the two-legged token from step 1 of the handshake is sent instead of the final three-legged SSA access token.

For the complete list with statuses, affected endpoints, symptoms, and workarounds, see [Known Issues](known-issues.md).

## [Next steps](#next-steps)

- Get started with the [How-to guide.](https://aps.autodesk.com/en/docs/ssa/v1/tutorials/)
- Explore [Code Samples](https://aps.autodesk.com/en/docs/ssa/v1/code_samples/code_samples/) to discover how the Secure Service Account API is used in applications.

## [Terms of service](#terms-of-service)

The **Secure Service Account API** is subject to [Autodesk Platform Services Terms of Service.](https://www.autodesk.com/company/legal-notices-trademarks/terms-of-service-autodesk360-web-services/forge-platform-web-services-api-terms-of-service)
