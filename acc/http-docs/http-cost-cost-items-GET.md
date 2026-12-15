# v1/containers/{containerId}/cost-items

Source: https://aps.autodesk.com/en/docs/acc/reference/http/cost-cost-items-GET/

---

Cost Items

GET

# v1/containers/{containerId}/cost-items

Retrieves a list of all cost items in the specified cost container for a project.

  Note that this endpoint is compatible with both BIM 360 and Forma projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/cost/v1/containers/:containerId/cost-items |
| --- | --- |
| Authentication Context | User context required |
| Required OAuth Scopes | `data:read` |
| Data Format | JSON |

### Request

## [Headers](#headers)

- Authorization*string Must be `Bearer <token>`, where `<token>` is a three-legged access token obtained via an [Authorization Code flow](../../oauth/how-to-docs/get-3-legged-token.md) or a [Secure Service Account (SSA) flow](../../ssa/tutorials-docs/getting-started-with-ssa-task3-generate-3-legged-access-token.md). The SSA flow is designed for headless server-to-server operations. While it functions like a two-legged flow (no user interaction), it is classified as three-legged because it preserves user context.
- regionstring Specifies the region where the project data resides. By default, the request is routed automatically. However, specifying the region can improve performance by avoiding lookup overhead.Possible values: country or region codes such as `US` or `EMEA`. For the full list of supported regions, see the [Forma Regions](https://aps.autodesk.com/en/docs/acc/v1/overview/acc-regions/) page.To verify your project’s region, refer to the *Working with BIM 360 Services in Different Regions* section on the [API Basics](https://aps.autodesk.com/en/docs/bim360/v1/overview/basics/#bim-360-account-admin) page.

* Required

### Request

## [URI Parameters](#uri-parameters)

| containerId   string: UUID | The ID of the project (the container ID is the same as the project ID). To obtain the project ID, see [GET projects](http-admin-accounts-accountidprojects-GET.md). |
| --- | --- |

### Request

## [Query String Parameters](#query-string-parameters)

| filter[id]   array: string: uuid | Returns only the items that are identified by the provided list of item IDs. Separate multiple IDs with commas. For example, `filter[id]=id1,id2`. |
| --- | --- |
| filter[number]   array: string | Returns only the items that are identified by the provided list of auto-generated sequence numbers. Separate multiple numbers with commas; for example, `filter[number]=0001,0002`. |
| filter[changeOrderId]   array: string: uuid | The change order ID. Separate multiple IDs with commas. For example,``filter[changeOrderId]=id1,id2``. |
| filter[budgetId]   array: string: uuid | Returns only tracking item instances that belong to the budgets identified by the provided list of budget IDs (separated with commas). For example, `filter[budgetId]=id1,id2`. Note that you can return the instances that are not linked to any budget using `filter[budgetId]=blank`. To find budget IDs, call [GET budgets](http-cost-budgets-GET.md) and inspect `results.id` in the response. |
| filter[segmentCode]   array: string | Filters results to budgets or budget-linked entities (cost items, expense items, payment items) matching specified segment codes. Format each filter as `<segment name>:<segment code>`. <br>Segment names are resolved at query time to the project’s budget code structure. Matching is case-insensitive on segment name and exact on segment code; partial matches are not supported.<br>For partner integrations, use stable segment names agreed in the integration template (for example, `CSI`, `Division`, `Cost Type`).<br>Multiple codes for the same segment are combined with OR. For example, `filter[segmentCode]=CSI:03,04` matches CSI code `03` or `04`. Multiple segment groups are combined with AND. For example, `filter[segmentCode]=CSI:03,04,Division:10` matches (CSI is `03` or `04`) and Division is `10`.<br>When segment names or codes contain a colon, double-URL-encode them. For example, `filter[segmentCode]=CSI:033000` or `filter[segmentCode]=Cost%253ACenter:03%253A30%253A00`.<br>On budget-linked entities, matching budget IDs are resolved first and applied as an additional `filter[budgetId]`.<br>If the project has more than one segment with the same name, this filter fails. For example, `filter[segmentCode]=CSI:001` fails when the project has two segments both named `CSI`. |
| filter[externalSystem]   string | Filters results to only include items from the specified external ERP system. Use this to identify or search for items synchronized from a particular integrated system. For example, `filter[externalSystem]=Sage300`. <br>Max length: 255 |
| filter[externalId]   array: string | Filters results to only include items identified by the specified external ERP system IDs. Use this ID to track or correlate data with an integrated ERP system. Separate multiple IDs with commas. For example, `filter[externalId]=id1,id2`. |
| filter[lastModifiedSince]   string | Returns only items that were modified since the specified date and time, in ISO 8601 format. For example, `filter[lastModifiedSince]=2020-03-01T13:00:00Z`. |
| filter[createdAt]   string | Filters results by creation date using ISO 8601 format. Accepts a single date or a range using **lowerValue..upperValue**, **lowerValue..**, or **..upperValue** syntax. Range tests are always inclusive of their endpoints. For example, `filter[createdAt]=2020-10-31T14:48:00.000Z..2020-11-01T14:48:00.000Z`. |
| filter[contractId]   array: string: uuid | Filters results to only include items associated with the specified contract IDs. Separate multiple IDs with commas. For example, `filter[contractId]=id1,id2`. <br>Use `filter[contractId]=blank` to return items not linked to any contract. |
| filter[budgetStatus]   array: string | Returns only the items that are linked to budgets that have the specified status codes. Separate multiple codes with commas. For example, `filter[budgetStatus]=draft,open`. Possible values `draft`, `open`, `submitted`, `accepted`, `approved`, `executed`, `rejected`. For more information about cost item budget statuses, see [Cost Item Statuses](https://help.autodesk.com/view/BUILD/ENU/?guid=Cost_Change_Order_Statuses#cost-item-statuses). |
| filter[costStatus]   array: string | Returns only the items that have the specified status codes. Separate multiple codes with commas. For example, `filter[budgetStatus]=draft,open`. Possible values `draft`, `open`, `pricing`, `proposed`, `accepted`, `approved`, `executed`, `rejected`. For more information about cost item cost statuses, see [Cost Item Statuses](https://help.autodesk.com/view/BUILD/ENU/?guid=Cost_Change_Order_Statuses#cost-item-statuses). |
| limit   int | The maximum number of records returned per page. Default: `100`. A page may contain fewer records than the limit if there are fewer matching items or if it is the last page of results. |
| offset   int | The number of records to skip before returning results. Used together with `limit` to paginate through results, where `offset` specifies the starting point and `limit` specifies the number of records to return. |
| sort   string | Field to sort cost item results by. Only fields stored at the cost item database level are supported. Allowed values: `name`, `number`, `estimated`, `proposed`, `submitted`, `approved`, `committed`, `createdAt`, `updatedAt`. Multiple comma separated attributes are supported. Each attribute can be sorted in `asc` (default) or `desc` order. For example, `sort=name desc`. |
| include   array: string | A list of resources related to the returned cost items to include in the response. Resources can have a maximum length of 100. For example, `include=changeOrders` returns the change orders that contain each cost item. `include=attributes` returns custom attributes, which represent the “properties” in the response. Possible values: `budget`, `changeOrders`, `subCostItems`, `attributes`. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Success |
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

Expand all

| pagination   object | Contains pagination information when data is returned page by page. |
| --- | --- |
| limit   int | The maximum number of records returned in the response. |
| offset   int | The number of records skipped before returning the page of results. |
| totalResults   int | The total number of records that matched the request criteria. |
| nextUrl   string | The URL for the next request to retrieve the next page of results. Max length: 2000. <br>Max length: 2000 |
| results   array: object |  |
| id   string: UUID | The unique identifier of the cost item. |
| number   string | The system generated sequential number. |
| splitNumber   object | Not relevant |
| prefix   string | Not relevant |
| number   string | Not relevant |
| postfix   string | Not relevant |
| isFreeModify   boolean | Not relevant |
| name   string | The name of the cost item. <br>Max length: 255 |
| description   string | A detailed description of the cost item. |
| budgetId   string,null | The ID of the budget to which the cost item is linked. |
| contractId   string,null | The ID of the contract to which the cost item is linked. |
| budgetStatus   string,null | The current budget status of the cost item, indicating its lifecycle stage. <br>Possible values: `draft`, `open`, `submitted`, `accepted`, `approved`, `executed`, `revising`, `rejected`, `void`.<br>Note that you can only change the status by updating the associated change order. |
| costStatus   string,null | The current financial approval status of the cost item. <br>Possible values: `draft`, `open`, `revising`, `pricing`, `proposed`, `approved`, `executed`, `rejected`, `contracted`, `accepted`, `void`.<br>Note that the cost status can only be changed by updating the associated change order. |
| scope   enum:string | Defines the project’s scope status of the cost item. Possible values: `out`, `in`, `tbd`, `budgetOnly`, `contingency`. |
| type   string | The category or classification of the cost item, which the Project Admin can customize. |
| isMarkup   boolean | Indicates if the cost item includes a markup. <br>`true`: the item is a markup cost item.<br>`false`: (default) the item is not a markup cost item. |
| estimated   number,string,null | The rough estimate of the cost item without a formal quote. |
| proposed   number,string,null | The quoted cost of the cost item provided by the supplier. |
| submitted   number,string,null | The amount submitted to the owner for approval. |
| approved   number,string,null | The amount approved by the owner. |
| committed   number,string,null | The amount committed to the supplier. |
| inputQuantity   number,null | The initial quantity of the proposed cost item as specified in the budget or contract. |
| quantity   number | The total quantity of the cost item. |
| unit   string | The unit of measurement for the cost item. |
| scopeOfWork   string | The scope of work of the cost items, formatted as Tiptap rich text (<https://tiptap.dev/introduction/>). |
| note   string | A note associated with the cost item, formatted as Tiptap rich text (<https://tiptap.dev/introduction/>). |
| proposedExchangeRate   number,string,null | The exchange rate used for the `proposed` cost. If multi-currency was not enabled, the value is set to `1` regardless of the specified rate. Default value: `1`. |
| committedExchangeRate   number,string,null | The exchange rate used for the `committed` cost. If multi-currency was not enabled, the value is set to `1` regardless of the specified rate. Default value: `1`. |
| budgetTransferId   string,null | Not relevant |
| budgetTransferItemId   string,null | Not relevant |
| activeCost   number,string,null | The effective cost-side amount of the cost item, automatically derived from the cost item’s `costStatus` and the most relevant amount field. For example, `committed` when `costStatus` is `approved` or `executed`. Read-only; computed server-side whenever the cost item is updated. |
| activeBudget   number,string,null | The effective budget-side amount of the cost item, automatically derived from the cost item’s `budgetStatus` and the most relevant amount field. For example, `approved` when `budgetStatus` is `approved` or `executed`. Read-only; computed server-side whenever the cost item is updated. |
| locations   array,null | A list of the IDs of the project locations where this item applies. <br>For more information, see the Locations [Help documentation](https://aps.autodesk.com/en/docs/bim360/v1/reference/http/locations-nodes-GET/) help. |
| locationPaths   array,null | A list of the IDs of the project locations where this item applies, along with the node paths of these locations in the project’s locations tree. <br>For more information, see the Locations [Help documentation](https://aps.autodesk.com/en/docs/bim360/v1/reference/http/locations-nodes-GET/) help. |
| externalId   string | The identifier assigned to an item in its original external ERP system. Use this ID to track and look up data within the integrated system. Note that this value comes from the item’s ID in the external system. <br>Max length: 255 |
| externalSystem   string | The name of the external ERP system integrated with Cost Management. Use this name to identify and search for data within the integrated system. <br>Max length: 255 |
| externalMessage   string | A message generated by the external ERP system that explains the sync status of the integration. For example, common values include `success` or `fail` to indicate the result of the integration operation. <br>Max length: 255 |
| lastSyncTime   datetime: ISO 8601 | The date and time when the item was last synchronized with the external ERP system. This value is updated by the external system and is in ISO 8601 format. |
| integrationState   string,null | The state of the item during the integration with the external ERP system (such as SignNow). An item can be a `budget`, `contract`, `main contract`, `main contract item`, `cost item`, `expense`, `expense item`, `change order`, or `schedule of value`. For more details, see [Integrate with External System](../how-to-docs/cost-integrate-with-external-system.md) tutorial. Possible values: <br>`locked`: the item is currently locked within the ERP system, preventing modifications until unlocked. To unlock and modify the item, use the relevant PATCH endpoint to set `integrationState` to `null`. For example, for a budget, call [PATCH budgets](http-cost-budgets-budgetId-PATCH.md). For a contract, call [PATCH contracts](http-cost-contracts-contractId-PATCH.md). For more details, see the [Help documentation](https://help.autodesk.com/view/BUILD/ENU/?guid=Integrated_and_Locked).<br>`integrated`: the item has been successfully added to the ERP system.<br>`failed`: the item encountered an error during the integration process and was not successfully added to the ERP system. For example, if a user tries to integrate `contracts` from an ERP system and the updates fail, the `integrationState` can be set to `failed`. Retry the sync process or analyze the issue if it continues to fail.<br>`null`: The item has not been integrated with the ERP system. This is default value.<br>For more information regarding integrations within the Cost Management system, see [Integrations in Cost Management](https://help.autodesk.com/view/BUILD/ENU/?guid=Cost_Integrations). |
| integrationStateChangedAt   string,null | The date and time that the item’s integration status was last changed. |
| integrationStateChangedBy   string,null | The user who last changed the integration status. This is the ID of a user managed by the BIM 360/Forma Admin. |
| createdAt   datetime: ISO 8601 | The date and time that the item was created, in ISO 8601 format. |
| updatedAt   datetime: ISO 8601 | The date and time that the item was last updated, in ISO 8601 format. |

## [Example](#example)

Success

### Request

```
curl -v 'https://developer.api.autodesk.com/cost/v1/containers/e94b9bc8-1775-4d76-9b1d-c613e120ccff/cost-items?filter[lastModifiedSince]=2020-03-01T13:00:00Z&filter[createdAt]=2020-10-31T14:48:00.000Z..2020-11-01T14:48:00.000Z&filter[budgetStatus]=open&filter[costStatus]=open&limit=100&sort=name,number desc' \
  -H 'Authorization: Bearer AuIPTf4KYLTYGVnOHQ0cuolwCW2a'

```

### Response

```
{
  "pagination": {
    "limit": 20,
    "offset": 0,
    "totalResults": 1,
    "nextUrl": ""
  },
  "results": [
    {
      "id": "02fd1230-7d9c-11e8-9262-abe29bdc14f2",
      "number": 1,
      "splitNumber": {
        "prefix": "INT-",
        "number": 1,
        "postfix": "-XYZ",
        "isFreeModify": false
      },
      "name": "Revised Entry Details per RFI-001",
      "description": "Revised Entry Details per RFI-001",
      "budgetId": "227e1360-9481-11e8-87fb-215990a8aeb3",
      "contractId": "48dba1a0-2a8e-11ee-b1a7-2f4a196105cb",
      "budgetStatus": "open",
      "costStatus": "open",
      "scope": "in",
      "type": "Purchase Order",
      "isMarkup": false,
      "estimated": "1000.0000",
      "proposed": "1000.0000",
      "submitted": "1000.0000",
      "approved": "1000.0000",
      "committed": "1000.0000",
      "inputQuantity": 1,
      "quantity": 1,
      "unit": "ls",
      "scopeOfWork": "",
      "note": "",
      "proposedExchangeRate": "1.0000",
      "committedExchangeRate": "1.0000",
      "budgetTransferId": "48dba1a0-2a8e-11ee-b1a7-2f4a196105cb",
      "budgetTransferItemId": "48dba1a0-2a8e-11ee-b1a7-2f4a196105cb",
      "activeCost": "1000.0000",
      "activeBudget": "1000.0000",
      "locations": [
        "683904a0-47ce-4146-ac2d-a3840f00e0f4"
      ],
      "locationPaths": [
        "683904a0-47ce-4146-ac2d-a3840f00e0f4"
      ],
      "externalId": "10010-99-AB",
      "externalSystem": "Sage300",
      "externalMessage": "Success.",
      "lastSyncTime": "2019-09-05T01:00:12.989Z",
      "integrationState": "locked",
      "integrationStateChangedAt": "2019-09-05T01:00:12.989Z",
      "integrationStateChangedBy": "CED9LVTLHNXV",
      "createdAt": "2019-01-06T01:24:22.678Z",
      "updatedAt": "2019-09-05T01:00:12.989Z"
    }
  ]
}

```

Show More
