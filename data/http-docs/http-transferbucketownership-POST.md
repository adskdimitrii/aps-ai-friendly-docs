# oss/v2/buckets/{bucketKey}/transfer

Source: https://aps.autodesk.com/en/docs/data/v2/reference/http/transferbucketownership-POST/

---

Transfer Bucket Ownership

POST

# oss/v2/buckets/{bucketKey}/transfer

Transfers ownership of a bucket from one application to another.

Ownership transfer is a two-step process:

1. The current owner initiates the transfer.
2. The target application accepts the transfer.

Once a transfer is initiated, the bucket enters a transitional state in which both the current owner and the target application have full ownership privileges and can perform the same bucket operations. The only exception is the List Buckets operation, which lists the bucket only for the target application.

The transfer is completed when the target application accepts the transfer. At that point, the target application becomes the sole owner of the bucket.

**Note:**

- Transferring a bucket changes only the bucket owner. Ownership of existing objects within the bucket is not changed.
- Existing objects retain the ownership metadata of the application that originally uploaded them.
- After the transfer is completed, the new bucket owner has full access to all objects in the bucket, regardless of the original object owner.
- Transfer requests do not currently expire. A transfer may remain in the transitional state indefinitely until it is accepted by the target application. However, long-term reliance on this transitional state is not recommended.

## [Resource Information](#resource-information)

| Method and URI | POST https://developer.api.autodesk.com/oss/v2/buckets/{bucketKey}/transfer |
| --- | --- |
| Authentication Context | App only |
| Required OAuth Scopes | `bucket:update` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a two-legged access token obtained via a [Client Credentials Grant flow](../../oauth/how-to-docs/get-2-legged-token.md). |
| --- | --- |
| Content-Type*   string | Must be `application/json` |

* Required

### Request

## [URI Parameters](#uri-parameters)

| bucketKey   string | The unique identifier of the bucket whose ownership is being transferred. The bucket key must be URL-encoded. |
| --- | --- |

### Request

## [Body Structure](#body-structure)

| operation*   enum:string | The transfer operation to perform. Possible values: <br>`initiate`: Initiates a bucket ownership transfer by specifying the target application that will become the new owner. This operation can only be performed by the current bucket owner.`complete`: Accepts and completes a pending bucket ownership transfer. This operation can only be performed by the target application specified when the transfer was initiated.`cancel`: Cancels a pending bucket ownership transfer before it is completed. This operation can be performed by either the current bucket owner or the target application. |
| --- | --- |
| key   string | The client ID of the application that will become the new bucket owner. <br>`key` must be specified only when `operation` is set to `initiate`. It must not be specified when `operation` is `complete` or `cancel`.<br>**Important:** The service does not validate `key`. If you specify an invalid client ID, the request still returns HTTP status `200`. After a successful `initiate` request, the bucket enters a transitional state even when `key` is invalid. |

* Required

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | The transfer request was successfully accepted by the service. |
| --- | --- |
| 400   Bad Request | OSS was unable to process the request. The syntax of the request is malformed or the request is missing a required header. Do not repeat the request without fixing the issue. The response body may indicate what is wrong with the request |
| 401   Unauthorized | The supplied authorization header was not valid or the supplied token scope was not acceptable. Verify authentication and try again. |
| 403   Forbidden | The request was successfully validated but lacking the required permissions. Verify your credentials and permissions before you send this request again. |
| 404   Not Found | The requested resource could not be found. Verify the IDs of the resources you requested before you send this request again. |
| 500   Internal Server Error | An unexpected error occurred on the server, preventing it from completing your request. Please try again later. If the issue persists, contact the support team for assistance. |

### Response

## [Body Structure (200)](#body-structure-200)

Response for 200 has no body.

## [Example 1](#example-1)

Transfer Bucket Ownership - Initiate Transfer (200). This example demonstrates successfully initiating the transfer of ownership of a bucket named `bucket-to-transfer` from one application to another application with the client ID `RCLoDyASA82T41wpqYv5b2QrgHrcofVY`.

### Request

```
curl -v 'https://developer.api.autodesk.com/oss/v2/buckets/bucket-to-transfer/transfer' \
 -X POST \
 -H "Authorization: Bearer eyJh..." \
 -H 'Content-Type: application/json' \
 --data '{
    "operation": "initiate",
    "key": "RCLoDyASA82T41wpqYv5b2QrgHrcofVY"
  }'

```

Show More

### Response

```
HTTP/1.1 200 OK
Server: nginx
Date: Thu, 18 Jun 2026 06:27:42 GMT
Content-Length: 0
Connection: keep-alive
x-ads-region: US
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-frame-options: SAMEORIGIN
x-request-id: 78c58744-40bd-4bb0-a1b9-58a9f12a8a4b

```

Show More

## [Example 2](#example-2)

Transfer Bucket Ownership - Cancel Transfer (200). This example demonstrates successfully canceling the transfer of ownership of the bucket named `bucket-to-transfer`.

### Request

```
curl -v 'https://developer.api.autodesk.com/oss/v2/buckets/bucket-to-transfer/transfer' \
 -X POST \
 -H "Authorization: Bearer eyJh..." \
 -H 'Content-Type: application/json' \
 --data '{
    "operation": "cancel"
  }'

```

### Response

```
HTTP/1.1 200 OK
Server: nginx
Date: Thu, 18 Jun 2026 06:27:33 GMT
Content-Length: 0
Connection: keep-alive
x-ads-region: US
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-frame-options: SAMEORIGIN
x-request-id: 3e23fba5-1ea0-4969-b865-43b979ed6a72

```

Show More

## [Example 3](#example-3)

Transfer Bucket Ownership - Complete Transfer (200). This example demonstrates successfully accepting the transfer of ownership of the bucket named `bucket-to-transfer`.

### Request

```
curl -v 'https://developer.api.autodesk.com/oss/v2/buckets/bucket-to-transfer/transfer' \
 -X POST \
 -H "Authorization: Bearer eyJh..." \
 -H 'Content-Type: application/json' \
 --data '{
    "operation": "complete"
  }'

```

### Response

```
HTTP/1.1 200 OK
Server: nginx
Date: Thu, 18 Jun 2026 06:25:57 GMT
Content-Length: 0
Connection: keep-alive
x-ads-region: US
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-frame-options: SAMEORIGIN
x-request-id: 464b89d1-7b99-492c-9601-ea93b858d814

```

Show More
