# v1/containers/{containerId}/cost-items/{costItemId}/sub-cost-items/{subCostItemsId}

Source: https://aps.autodesk.com/en/docs/acc/reference/http/cost-sub-cost-items-subCostItemsId-PATCH/

---

Sub Cost Items

PATCH

# v1/containers/{containerId}/cost-items/{costItemId}/sub-cost-items/{subCostItemsId}

Updates a sub cost item within a specific cost item.

  Note that this endpoint is compatible with both BIM 360 and Forma projects.

## [Resource Information](#resource-information)

| Method and URI | PATCH https://developer.api.autodesk.com/cost/v1/containers/:containerId/cost-items/:costItemId/sub-cost-items/:subCostItemsId |
| --- | --- |
| Authentication Context | User context required |
| Required OAuth Scopes | `data:write` |
| Data Format | JSON |

### Request

## [Headers](#headers)

| Authorization*   string | Must be `Bearer <token>`, where `<token>` is a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). <br>The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context. |
| --- | --- |
| Content-Type*   string | Must be `application/json` |
| region   string | Specifies the region where the project data resides. <br>By default, the request is routed automatically. However, specifying the region can improve performance by avoiding lookup overhead.<br>Possible values: country or region codes such as `US` or `EMEA`. For the full list of supported regions, see the [Forma Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page.<br>To verify your project’s region, refer to the *Working with BIM 360 Services in Different Regions* section on the [API Basics](https://aps.autodesk.com/en/docs/bim360/v1/overview/basics/#bim-360-account-admin) page. |

* Required

### Request

## [URI Parameters](#uri-parameters)

| containerId   string: UUID | The ID of the project (the container ID is the same as the project ID). To obtain the project ID, see [GET projects](http-admin-accounts-accountidprojects-GET.md). |
| --- | --- |
| costItemId   string: UUID | The ID of the cost item to which the sub cost item belongs. To find the cost item ID, call [GET cost-items](http-cost-cost-items-GET.md). |
| subCostItemsId   string: UUID | The ID of the sub cost item to be updated. To find the sub cost item ID, call [GET sub-cost-items](http-cost-sub-cost-items-GET.md). |

### Request

## [Body Structure](#body-structure)

| code   string | A user-defined identifier for the sub cost item, used for categorization or identification. <br>Max length: 255 |
| --- | --- |
| name   string | The name to give to the sub cost item. <br>Max length: 1024 |
| lockedField   string,null | The field that is locked for cost calculations. This ensures the locked value remains unchanged during updates. Possible values: `value`, `quantity`, `unitPrice`. For example, if you set `unitPrice` at $100, you can adjust the `quantity` while keeping the cost fixed. |
| quantity   number,string,null | The planned number of units for the sub cost item. |
| inputQuantity   number,string,null | The recorded input quantity, typically used in performance tracking. For example, in labor tracking, `inputQuantity` represents man-hours utilized. |
| unitPrice   number,string,null | The price per unit of the sub cost item. |
| unit   string | The unit of measurement for the sub cost item. This value is configured in the `Unit of measure` settings for the project. Common units include `ea` (Each), `gal` (Gallon), and various volume, length, and time measurements. <br>Max length: 1024 |
| value   number,string,null | The total value of the sub cost item, calculated as `quantity` * `unitPrice`. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | The sub cost item was successfully updated. |
| --- | --- |
| 400   Bad Request | The parameters are invalid. |
| 401   Unauthorized | The provided bearer token is invalid. |
| 403   Forbidden | Forbidden. The user or service represented by the bearer token does not have permission to perform this operation. |
| 404   Not Found | The resource or endpoint cannot be found. |
| 409   Conflict | The request could not be completed due to a conflict with the current state of the resource. |
| 429   Too Many Requests | Rate limit exceeded. Retry your request after a few minutes. |
| 500   Internal Server Error | An unexpected error occurred on the server. |
| 503   Service Unavailable | Service unavailable. |

### Response

## [Body Structure (200)](#body-structure-200)

| id   string: UUID | The unique ID of the sub cost item. |
| --- | --- |
| parentId   string,null | The unique ID of the parent sub cost item. A sub cost item has a parent Id when it is part of a hierarchical cost structure. Root sub cost items do not have a parent ID. |
| type   enum:string | The classification of the sub cost item that indicates its role in cost tracking and approval workflows. Possible values: `estimated`, `proposed`, `submitted`, `approved`, `committed`. <br>Max length: 255 |
| costItemId   string | The ID of the cost item to which the sub cost item belongs. |
| code   string | The identifier for the sub cost item. If copied from another model, for example, a `Contract SOV`, it inherits the code. Otherwise, it is manually assigned. <br>Max length: 255 |
| position   number,null | The position of the sub cost item relative to its sibling sub cost items. If a new sub cost item is assigned a position that already exists, the system shifts existing items downward to maintain order. |
| name   string | The name of the sub cost item. <br>Max length: 1024 |
| quantity   number,string,null | The planned number of units allocated for the sub cost item. |
| inputQuantity   number,string,null | The recorded input quantity, typically used in performance tracking. For example, in labor tracking, `inputQuantity` represents man-hours utilized. |
| unitPrice   number,string,null | The price per individual unit of the sub cost item. |
| unit   string | The unit of measurement for the sub cost item. This value is configured in the `Unit of measure` settings for the project. Common units include `ea` (Each), `gal` (Gallon), and various volume, length, and time measurements. <br>Max length: 1024 |
| value   number,string,null | The total value of the sub cost item, calculated as `quantity` * `unitPrice`. |
| sovId   string,null | Not relevant |
| createdAt   datetime: ISO 8601 | The date and time that the item was created, in ISO 8601 format. |
| updatedAt   datetime: ISO 8601 | The date and time that the item was last updated, in ISO 8601 format. |

## [Example](#example)

The sub cost item was successfully updated.

### Request

```
curl -v 'https://developer.api.autodesk.com/cost/v1/containers/e94b9bc8-1775-4d76-9b1d-c613e120ccff/cost-items/eb284d80-f026-11e7-98ee-cb31483cc0ac/sub-cost-items/9e027d30-9483-11e8-a7ec-7ddae203e404' \
  -X 'PATCH' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a' \
  -H 'Content-Type: application/json' \
  -d '{
        "code": "0002",
        "name": "concrete flooring",
        "lockedField": "value",
        "quantity": "1.0000",
        "inputQuantity": "1000.0000",
        "unitPrice": "1000.0000",
        "unit": "ea",
        "value": "1000.0000"
      }'

```

Show More

### Response

```
{
  "id": "8f127780-96d6-11e8-81a8-cd51c63a9484",
  "parentId": null,
  "type": "estimated",
  "costItemId": "eb284d80-f026-11e7-98ee-cb31483cc0ac",
  "code": "0002",
  "position": 1,
  "name": "concrete flooring",
  "quantity": "1.0000",
  "inputQuantity": "1000.0000",
  "unitPrice": "1000.0000",
  "unit": "ea",
  "value": "1000.0000",
  "sovId": "8f127780-96d6-11e8-81a8-cd51c63a9484",
  "createdAt": "2019-01-06T01:24:22.678Z",
  "updatedAt": "2019-09-05T01:00:12.989Z"
}

```

Show More
