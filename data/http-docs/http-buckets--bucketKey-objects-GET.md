# oss/v2/buckets/{bucketKey}/objects

Source: https://aps.autodesk.com/en/docs/data/v2/reference/http/buckets-:bucketKey-objects-GET/

---

List Objects

GET

# oss/v2/buckets/{bucketKey}/objects

Retrieves a list of objects in the specified bucket.

Only the application that owns the bucket can call this operation. All other applications that call this operation will receive a “403 Forbidden” error.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/oss/v2/buckets/{bucketKey}/objects |
| --- | --- |
| Authentication Context | App only |
| Required OAuth Scopes | `data:read` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a two-legged access token obtained via a [Client Credentials Grant flow](../../oauth/how-to-docs/get-2-legged-token.md). |
| --- | --- |

* Required

### Request

## [URI Parameters](#uri-parameters)

| bucketKey   string | The unique ID of the bucket that contains the objects you are operating on. `bucketKey` must be URL-encoded. |
| --- | --- |

### Request

## [Query String Parameters](#query-string-parameters)

| limit   int | The maximum number of items to return per page. This parameter controls pagination by limiting the size of each response. <br>Acceptable values: 1-100. Default value: 10. |
| --- | --- |
| beginsWith   string | Filters the results by the value you specify. Only the objects with their `objectKey` beginning with the specified string are returned. |
| startAt   string | The ID of the last item from the previous result set. Use this parameter to retrieve the next page of results by starting from the item immediately following the specified ID. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | The requested objects were successfully retrieved. |
| --- | --- |
| 400   Bad Request | OSS was unable to process the request. The syntax of the request is malformed or the request is missing a required header. Do not repeat the request without fixing the issue. The response body may indicate what is wrong with the request |
| 401   Unauthorized | The supplied authorization header was not valid or the supplied token scope was not acceptable. Verify authentication and try again. |
| 403   Forbidden | The request was successfully validated but lacking the required permissions. Verify your credentials and permissions before you send this request again. |
| 500   Internal Server Error | An unexpected error occurred on the server, preventing it from completing your request. Please try again later. If the issue persists, contact the support team for assistance. |

### Response

## [Body Structure (200)](#body-structure-200)

Expand all

| items   array: object |  |
| --- | --- |
| bucketKey   string | The bucket key of the bucket that contains the object. |
| objectId   string | An identifier (URN) that uniquely and persistently identifies the object. |
| objectKey   string | A URL-encoded human-friendly name that identifies the object. |
| sha1   string | A hash value computed from the data of the object. |
| size   int | The total amount of storage space occupied by the object, in bytes. |
| contentType   string | The format of the data stored within the object, expressed as a MIME type. |
| location   string | A URL that points to the actual location of the object. |
| next   string | The URL to be used to retrieve the next page of results, if available. It will be present only when there are more items to be retrieved after the current set. |

## [Example](#example)

Successful object list (200)

### Request

```
curl -v "https://developer.api.autodesk.com/oss/v2/buckets/apptestbucket/objects?limit=1"
  -X GET
  -H "Authorization: Bearer ShiAeQ67rdNSfmyEmtGW8Lnrcqto"
  -H "Content-Type: application/json"

```

### Response

```
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Authorization
Access-Control-Allow-Methods: GET
Access-Control-Allow-Origin: *
Content-Type: application/json; charset=utf-8
Date: Sat, 21 May 2016 00:05:30 GMT
Server: Apigee Router
Connection: keep-alive

      {
  "items" : [
    {
      "bucketKey" : "apptestbucket",
      "objectKey" : "objectKeyFoo",
      "objectId" : "urn:adsk.objects:os.object:apptestbucket/objectKeyFoo",
      "sha1" : "cdbf71bfc07cbc18372a5dd4b6e161463cb7fd35",
      "size" : 7,
      "location" : "https://developer.api.autodesk.com/oss/v2/buckets/apptestbucket/objects/objectKeyFoo"
    }
  ],
  "next" : "https://developer.api.autodesk.com/oss/v2/buckets/apptestbucket/objects?startAt=objectKeyFoo&limit=1"
}

```

Show More
