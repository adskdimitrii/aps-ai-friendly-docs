# v1/containers/{containerId}/budgets

Source: https://aps.autodesk.com/en/docs/acc/reference/http/cost-budgets-GET/

---

Budgets

GET

# v1/containers/{containerId}/budgets

Returns all the budgets in a specific project.

  Note that this endpoint is compatible with both BIM 360 and Forma projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/cost/v1/containers/:containerId/budgets |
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

| include   array: string | A list of nested resources top include in the response. For example, `include=subitems` will return the sub budget items. `include=attributes` will return custom attributes which represents the “properties” in the response. If `idOnly` is set, the response will only include a list of ids, and other include will be ignored. Possible values: `subitems`, `attributes`, `contract`, `mainContract`, `mainContractItem`, `segments`, `idOnly`, `compounded`. |
| --- | --- |
| filter[rootId]   array: string: uuid | Query related sub-items for the given root item ID. Separate multiple IDs with commas. For example, `filter[rootId]=id1,id2`. |
| filter[id]   array: string: uuid | Returns only the items that are identified by the provided list of item IDs. Separate multiple IDs with commas. For example, `filter[id]=id1,id2`. |
| filter[lastModifiedSince]   string | Returns only items that were modified since the specified date and time, in ISO 8601 format. For example, `filter[lastModifiedSince]=2020-03-01T13:00:00Z`. |
| filter[externalSystem]   string | Filters results to only include items from the specified external ERP system. Use this to identify or search for items synchronized from a particular integrated system. For example, `filter[externalSystem]=Sage300`. <br>Max length: 255 |
| filter[externalId]   array: string | Filters results to only include items identified by the specified external ERP system IDs. Use this ID to track or correlate data with an integrated ERP system. Separate multiple IDs with commas. For example, `filter[externalId]=id1,id2`. |
| filter[code]   array: string | Filters results to only include items identified by the specified codes. Separate multiple codes with commas. For example, `filter[code]="2703,2704"`. <br>Note that codes in numeric format must be enclosed in double quotes, even if single; for example, `filter[code]="1"` or `filter[code]="122.221"`. |
| filter[segmentCode]   array: string | Filters results to budgets or budget-linked entities (cost items, expense items, payment items) matching specified segment codes. Format each filter as `<segment name>:<segment code>`. <br>Segment names are resolved at query time to the project’s budget code structure. Matching is case-insensitive on segment name and exact on segment code; partial matches are not supported.<br>For partner integrations, use stable segment names agreed in the integration template (for example, `CSI`, `Division`, `Cost Type`).<br>Multiple codes for the same segment are combined with OR. For example, `filter[segmentCode]=CSI:03,04` matches CSI code `03` or `04`. Multiple segment groups are combined with AND. For example, `filter[segmentCode]=CSI:03,04,Division:10` matches (CSI is `03` or `04`) and Division is `10`.<br>When segment names or codes contain a colon, double-URL-encode them. For example, `filter[segmentCode]=CSI:033000` or `filter[segmentCode]=Cost%253ACenter:03%253A30%253A00`.<br>On budget-linked entities, matching budget IDs are resolved first and applied as an additional `filter[budgetId]`.<br>If the project has more than one segment with the same name, this filter fails. For example, `filter[segmentCode]=CSI:001` fails when the project has two segments both named `CSI`. |
| limit   int | The maximum number of records returned per page. Default: `100`. A page may contain fewer records than the limit if there are fewer matching items or if it is the last page of results. |
| offset   int | The number of records to skip before returning results. Used together with `limit` to paginate through results, where `offset` specifies the starting point and `limit` specifies the number of records to return. |
| sort   string | Sorts budget results by a budget-level field in ascending or descending order. Supported fields: `id`, `mainContractItemId`, `rootId`, `parentId`, `name`, `description`, `unit`, `code`, `scope`, `plannedStartDate`, `plannedEndDate`, `actualStartDate`, `actualEndDate`, `forecastingMethod`, `quantity`, `inputQuantity`, `unitPrice`, `ratio`, `originalAmount`, `originalBudget`, `revisedBudget`, `projectedBudget`, `origCommitment`, `forecastFinalCost`, `integrationState`, `integrationStateChangedAt`, `integrationStateChangedBy`, `createdAt`, `updatedAt`, `externalSystem`, `externalId`, `lastSyncTime`, `externalMessage`. Multiple comma separated attributes are supported. Each attribute can be sorted in `asc` (default) or `desc` order. For example, `sort=name,createdAt desc`. |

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
| results   array: object | The detailed budgets. |
| id   string: UUID | Unique identifier of the budget. |
| parentId   string,null | ID of a parent budget, `null` for root budgets. |
| code   string | Unique code compliant with the budget code template defined by the project admin. <br>Max length: 255 |
| scope   enum:string | The scope of the budget. Possible values are `budgetOnly` and `budgetAndCost`. |
| subItems   array,null | The sub-budget in the root budget. <br>Max length: 255 |
| budgetCode   object,null | Budget code template and budget segment codes used in the budget. Not applicable for sub-budget. |
| codeSegmentValues   object | Not relevant |
| classificationValues   object | Not relevant |
| *   object | Not relevant |
| nodeId   string: UUID | Not relevant |
| nodeCode   string | Not relevant |
| idPath   array: string | Not relevant |
| codePath   array: string | Not relevant |
| classifications   array: object | Not relevant |
| treeId   string: UUID | Not relevant |
| treeName   string | Not relevant |
| nodeId   string: UUID | Not relevant |
| nodeCode   string | Not relevant |
| name   string | The name of the budget. <br>Max length: 1024 |
| description   string | The detail description of the budget. <br>Max length: 2048 |
| quantity   number | The quantity of labor, material,… planned for the budget. |
| inputQuantity   number,null | The input quantity planned for the budget. |
| ratio   number | The ratio of the quantity the resources used on the budget. |
| unitPrice   number,string,null | Unit price of a budget. |
| unit   string | Unit of measures used in the budget. |
| originalAmount   number | Original amount of the budget, equals to `quantity` * `unitPrice` |
| milestoneId   string,null | Not relevant |
| internalAdjustment   number | Amount of internal transfers between budgets |
| approvedOwnerChanges   number | The total amount of changes approved by the owner. User customizable. |
| pendingOwnerChanges   number | The total amount of changes waiting for the approval by the owner. User customizable. |
| originalCommitment   number | The original amount committed in the supplier contract. User customizable. |
| approvedChangeOrders   number | The total amount of changes committed to the supplier. User customizable. |
| approvedInScopeChangeOrders   number | The total amount of in-scope changes committed to the supplier. User customizable. |
| pendingChangeOrders   number | The total amount of changes not committed to the supplier. User customizable. |
| reserves   number | The total amount of changes under estimation. User customizable. |
| actualQuantity   number | The total of the actual quantity of labor, material,… for the budget. |
| actualUnitPrice   number,string,null | Average unit price for the actual cost of the budget. |
| actualCost   number | The total amount of actual cost of the budget. User customizable. |
| mainContractId   string: UUID | Not relevant |
| mainContractAmountSource   enum:string | Not relevant |
| isMarkup   boolean | Not relevant |
| contractIds   array: string | Not relevant |
| costUnitPrice   number,string,null | Not relevant |
| customBaseValues   object | Not relevant |
| *   number,null | Not relevant |
| locations   array,null | A list of the IDs of the project locations where this item applies. <br>For more information, see the Locations [Help documentation](https://aps.autodesk.com/en/docs/bim360/v1/reference/http/locations-nodes-GET/) help. |
| locationPaths   array,null | A list of the IDs of the project locations where this item applies, along with the node paths of these locations in the project’s locations tree. <br>For more information, see the Locations [Help documentation](https://aps.autodesk.com/en/docs/bim360/v1/reference/http/locations-nodes-GET/) help. |
| plannedStartDate   string,null | Not relevant |
| plannedEndDate   string,null | Not relevant |
| actualStartDate   string,null | Not relevant |
| actualEndDate   string,null | Not relevant |
| durationDays   number | Not relevant |
| uncommitted   number | The amount approved by the owner that has not yet been committed to the supplier. Calculated as `approvedOwnerChanges` - (`approvedChangeOrders` - `approvedInScopeChangeOrders`). User customizable. |
| revised   number | The owner’s total approved budget, calculated as `originalAmount` + `internalAdjustment` + `approvedOwnerChanges`. User customizable. |
| projectedCost   number | The total project cost including commitments or awards, approved and pending change orders, and reserves. For budgets, calculated as `originalCommitment` + `approvedChangeOrders` + `pendingChangeOrders` + `reserves`. For contracts, calculated as `awarded` + `approvedChangeOrders` + `pendingChangeOrders` + `reserves`. User customizable. |
| projectedBudget   number | The total project budget including pending changes and internal transfers, calculated as `revised` + pending internal budget transfers + `pendingOwnerChanges`. User customizable. |
| forecastFinalCost   number | The total project cost with forecast adjustments applied, calculated as `projectedCost` + `adjustmentsTotal`. User customizable. |
| forecastVariance   number | The variance between projected budget and forecast final cost, calculated as `projectedBudget` - `forecastFinalCost`. User customizable. |
| forecastCostComplete   number | The estimated cost remaining to complete the project, calculated as `forecastFinalCost` - `actualCost`. User customizable. |
| varianceTotal   number | The variance between projected budget and projected cost, calculated as `projectedBudget` - `projectedCost`. User customizable. |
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
curl -v 'https://developer.api.autodesk.com/cost/v1/containers/e94b9bc8-1775-4d76-9b1d-c613e120ccff/budgets?filter[lastModifiedSince]=2020-03-01T13:00:00Z&limit=100&sort=name,createdAt desc' \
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
      "id": "683904a0-47ce-4146-ac2d-a3840f00e0f4",
      "parentId": "null",
      "code": "84720010130000GEN",
      "scope": "budgetAndCost",
      "subItems": "",
      "budgetCode": "",
      "codeSegmentValues": {},
      "classificationValues": {},
      "classifications": [
        {
          "treeId": "683904a0-47ce-4146-ac2d-a3840f00e0f4",
          "treeName": "Cost code",
          "nodeId": "683904a0-47ce-4146-ac2d-a3840f00e0f4",
          "nodeCode": "A.1.1"
        }
      ],
      "name": "Contingency",
      "description": "Reserved for contingency",
      "quantity": 50,
      "inputQuantity": 50,
      "ratio": 1,
      "unitPrice": "1000.0000",
      "unit": "LS",
      "originalAmount": 1000,
      "milestoneId": "227e1360-9481-11e8-87fb-215990a8aeb3",
      "internalAdjustment": 1000,
      "approvedOwnerChanges": 1000,
      "pendingOwnerChanges": 1000,
      "originalCommitment": 1000,
      "approvedChangeOrders": 1000,
      "approvedInScopeChangeOrders": 1000,
      "pendingChangeOrders": 1000,
      "reserves": 1000,
      "actualQuantity": 50,
      "actualUnitPrice": "1000.0000",
      "actualCost": 1000,
      "mainContractId": "f6445638-ca68-4e3c-9160-15864de6b818",
      "mainContractAmountSource": "forecastFinalCost",
      "isMarkup": false,
      "contractIds": [
        "48934441-e392-49d7-bf58-8dea43d413ae"
      ],
      "costUnitPrice": "1000.0000",
      "customBaseValues": {
        "submittedOwnerChangesOos": 16,
        "contingencyChanges": null
      },
      "locations": [
        "683904a0-47ce-4146-ac2d-a3840f00e0f4"
      ],
      "locationPaths": [
        "683904a0-47ce-4146-ac2d-a3840f00e0f4"
      ],
      "plannedStartDate": "2019-01-06",
      "plannedEndDate": "2020-01-06",
      "actualStartDate": "2019-01-06",
      "actualEndDate": "2020-02-10",
      "durationDays": 90,
      "uncommitted": 1000,
      "revised": 1000,
      "projectedCost": 1000,
      "projectedBudget": 1000,
      "forecastFinalCost": 1000,
      "forecastVariance": 1000,
      "forecastCostComplete": 1000,
      "varianceTotal": 1000,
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
