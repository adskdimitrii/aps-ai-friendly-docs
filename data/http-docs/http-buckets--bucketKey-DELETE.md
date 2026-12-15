# oss/v2/buckets/{bucketKey}

Source: https://aps.autodesk.com/en/docs/data/v2/reference/http/buckets-:bucketKey-DELETE/

---

Delete Bucket

DELETE

# oss/v2/buckets/{bucketKey}

WARNING: This operation permanently deletes the specified bucket. **It cannot be undone.**

Deletes the specified bucket. Only the application that owns the bucket can call this operation. All other applications that call this operation will receive a “403 Forbidden” error.

The initial processing of a bucket deletion request can be time-consuming. So, we recommend only deleting buckets containing a few objects, like those typically used for acceptance testing and prototyping.

**Note:** Bucket keys of deleted buckets will not be immediately available for reuse.

**Tip:** You can use the [Protect Bucket](http-post-oss-v2-buckets-bucketkey-pr-POST.md) operation to prevent accidental deletion.

## [Resource Information](#resource-information)

| Method and URI | DELETE https://developer.api.autodesk.com/oss/v2/buckets/{bucketKey} |
| --- | --- |
| Authentication Context | App only |
| Required OAuth Scopes | `bucket:delete` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a two-legged access token obtained via a [Client Credentials Grant flow](../../oauth/how-to-docs/get-2-legged-token.md). |
| --- | --- |

* Required

### Request

## [URI Parameters](#uri-parameters)

| bucketKey   string | The unique identifier of the bucket to delete. |
| --- | --- |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | The bucket deletion request was accepted. |
| --- | --- |
| 400   Bad Request | The request could not be processed due to malformed syntax or missing headers. |
| 401   Unauthorized | The supplied authorization header was not valid or the supplied token scope was not acceptable. Verify authentication and try again. |
| 403   Forbidden | The request was successfully validated but lacking the required permissions. Verify your credentials and permissions before you send this request again. |
| 404   Not Found | The specified `bucketKey` does not exist. |
| 409   Conflict | The specified bucket is already marked for deletion. |
| 500   Internal Server Error | An unexpected error occurred on the server, preventing it from completing your request. Please try again later. If the issue persists, contact the support team for assistance. |

### Response

## [Body Structure (200)](#body-structure-200)

Response for 200 has no body.

## [Example](#example)

Delete Bucket (200)

### Request

```
   curl -v "https://developer.api.autodesk.com/oss/v2/buckets/bucketexamplekey"
-X DELETE
-H "Authorization: Bearer kuhodzPEHSCrWH3Pm1WuBMBnxw39"

```

### Response

```
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Authorization, Accept-Encoding, Range, Content-Type
Access-Control-Allow-Methods: GET
Access-Control-Allow-Origin: *
Date: Wed, 25 May 2016 19:39:39 GMT
Server: Apigee Router
Content-Length: 0
Connection: keep-alive

```

Show More
