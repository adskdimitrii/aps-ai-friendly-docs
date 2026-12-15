# oss/v2/signedresources/{hash}

Source: https://aps.autodesk.com/en/docs/data/v2/reference/http/signedresources-:id-PUT/

---

Replace Object Using Signed URL

PUT

# oss/v2/signedresources/{hash}

Replaces an object that already exists on OSS, using an OSS signed URL.

The signed URL must fulfil the following conditions:

- The signed URL is valid (it has not expired as yet).
- It was generated with `write` or `readwrite` for the `access` parameter.

## [Resource Information](#resource-information)

| Method and URI | PUT https://developer.api.autodesk.com/oss/v2/signedresources/{hash} |
| --- | --- |
| Authentication Context | App only |
| Required OAuth Scopes | `data:write` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a two-legged access token obtained via a [Client Credentials Grant flow](../../oauth/how-to-docs/get-2-legged-token.md). |
| --- | --- |
| Content-Length*   integer | The size of the data contained in the request body, in bytes. |
| Content-Disposition   string | The suggested file name to use when this object is downloaded as a file. |
| x-ads-region   string | Specifies where the bucket containing the object is stored. Possible values are: <br>`US` - (Default) Data center for the US region.`EMEA` - Data center for the European Union, Middle East, and Africa.`AUS` - Data center for Australia.`CAN` - Data center for the Canada region.`DEU` - Data center for the Germany region.`IND` - Data center for the India region.`JPN` - Data center for the Japan region.`GBR` - Data center for the United Kingdom region. |
| If-Match   string | The current value of the `sha1` attribute of the object you want to replace. OSS checks the `If-Match` header against the `sha1` attribute of the object in OSS. If they match, OSS allows the object to be overwritten. Otherwise, it means that the object on OSS has been modified since you retrieved the `sha1` and the request fails. |
| Content-Type*   string | Must be `application/x-www-form-urlencoded` |

* Required

### Request

## [URI Parameters](#uri-parameters)

| hash   string | The ID component of the signed URL. <br>**Note:** The signed URL returned by [Generate Signed OSS URL](http-signedresources--id-GET.md) contains `hash` as a URI parameter. |
| --- | --- |

### Request

## [Body Structure](#body-structure)

| body*   string | The object to upload. |
| --- | --- |

* Required

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | The object was successfully replaced. |
| --- | --- |
| 400   Bad Request | OSS was unable to process the request. The syntax of the request is malformed or the request is missing a required header. Do not repeat the request without fixing the issue. The response body may indicate what is wrong with the request |
| 401   Unauthorized | The supplied authorization header was not valid or the supplied token scope was not acceptable. Verify authentication and try again. |
| 403   Forbidden | The request was successfully validated but lacking the required permissions. Verify your credentials and permissions before you send this request again. |
| 404   Not Found | The requested resource could not be found. Verify the IDs of the resources you requested before you send this request again. |
| 412 | The precondition failed. The value sent for the If-Match header does not match the `sha1` value stored in OSS for this object. |
| 500   Internal Server Error | An unexpected error occurred on the server, preventing it from completing your request. Please try again later. If the issue persists, contact the support team for assistance. |

### Response

## [Body Structure (200)](#body-structure-200)

| bucketKey   string | The bucket key of the bucket that contains the object. |
| --- | --- |
| objectId   string | An identifier (URN) that uniquely and persistently identifies the object. |
| objectKey   string | A URL-encoded human-friendly name that identifies the object. |
| sha1   string | A hash value computed from the data of the object. |
| size   int | The total amount of storage space occupied by the object, in bytes. |
| contentType   string | The format of the data stored within the object, expressed as a MIME type. |
| location   string | A URL that points to the actual location of the object. |

## [Example 1](#example-1)

Successful Upload with Signed URL (200)

Suppose someone created a signed resource with `write` access previously.

### Request

```
curl -v "https://developer.api.autodesk.com/oss/v2/buckets/bucketexamplekey/objects/testobject/signed?access=write"
  -X POST
  -H "Authorization: Bearer G2KbfMBjPEnU1vYu92JrcYukJEVw"
  -H "Content-Type: application/json;charset=UTF-8"
  --data '
  { }
  '

```

### Request

```
curl -v "https://developer.api.autodesk.com/oss/v2/signedresources/e63f23e2-2486-4f32-a921-bcfe8fade5e3"
  -X PUT
  -H "Content-Type: text/plain; charset=UTF-8"
  --data '
  BODY: new file content bytes...
  '

```

### Response

```
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Authorization, Accept-Encoding, Range, Content-Type
Access-Control-Allow-Methods: GET
Access-Control-Allow-Origin: *
Content-Type: application/json; charset=utf-8
Date: Wed, 25 May 2016 16:08:55 GMT
Server: Apigee Router
Content-Length: 372
Connection: keep-alive
      {
  "bucketKey" : "bucketexamplekey",
  "objectId" : "urn:adsk.objects:os.object:bucketexamplekey/testobject",
  "objectKey" : "testobject",
  "sha1" : "4c33cac14fbb94bd467caa97902aa6550992f0b6",
  "size" : 31,
  "contentType" : "text/plain; charset=UTF-8",
  "location" : "https://developer.api.autodesk.com/oss/v2/buckets/bucketexamplekey/objects/testobject"
}

```

Show More

## [Example 2](#example-2)

Forbidden Upload to Signed URL (403)

If the signed resource did not have `write` access previously, it is not possible to update it.

### Request

```
    curl -v "https://developer.api.autodesk.com/oss/v2/signedresources/e63f23e2-2486-4f32-a921-bcfe8fade5e3"
-X PUT
-H "Content-Type: text/plain; charset=UTF-8"
--data '
BODY: new file content bytes...
'

```

### Response

```
      Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Authorization, Accept-Encoding, Range, Content-Type
Access-Control-Allow-Methods: GET
Access-Control-Allow-Origin: *
Content-Type: application/json; charset=utf-8
Date: Wed, 25 May 2016 16:08:55 GMT
Server: Apigee Router
Content-Length: 372
Connection: keep-alive
      HTTP/1.1 403 Forbidden
      {
    "reason" : "Signed Resource does not grant write permissions"
}

```

Show More
