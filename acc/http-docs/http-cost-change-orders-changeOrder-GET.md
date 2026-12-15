# v1/containers/{containerId}/change-orders/{changeOrder}

Source: https://aps.autodesk.com/en/docs/acc/reference/http/cost-change-orders-changeOrder-GET/

---

Change Orders

GET

# v1/containers/{containerId}/change-orders/{changeOrder}

Retrieves a list of change orders of a specified change order type, including PCO (potential change orders), RFQ (requests for quote), SCO (supplier change orders), RCO (requests for change order), and OCO (owner change orders). The fields returned in the response vary according to the type of change order that you request.
Note that requests for change order (RCO) may be referred to as “change order requests” (COR) in some Construction Cloud contexts. These two terms are interchangeable.

  Note that this endpoint is compatible with both BIM 360 and Forma projects.

## [Resource Information](#resource-information)

| Method and URI | GET https://developer.api.autodesk.com/cost/v1/containers/:containerId/change-orders/:changeOrder |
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
| changeOrder   enum:string | The type of change order. Possible values are `pco` (Potential Change Order), `rfq` (Request for Quote), `rco` (Request for Change Order), `oco` (Owner Change Order), and `sco` (Subcontractor Change Order). |

### Request

## [Query String Parameters](#query-string-parameters)

| limit   int | The maximum number of records returned per page. Default: `100`. A page may contain fewer records than the limit if there are fewer matching items or if it is the last page of results. |
| --- | --- |
| offset   int | The number of records to skip before returning results. Used together with `limit` to paginate through results, where `offset` specifies the starting point and `limit` specifies the number of records to return. |
| sort   string | A field to sort results by. Only fields stored at the change order database level are supported. Possible values: `name`, `number`, `createdAt`, `updatedAt`, `statusChangedAt`. Multiple comma separated attributes are supported. Each attribute can be sorted in `asc` (default) or `desc` order. For example, `sort=name desc`. |
| filter[id]   array: string: uuid | Returns only the items that are identified by the provided list of item IDs. Separate multiple IDs with commas. For example, `filter[id]=id1,id2`. |
| filter[number]   array: string | Returns only the items that are identified by the provided list of auto-generated sequence numbers. Separate multiple numbers with commas; for example, `filter[number]=0001,0002`. |
| filter[sourceId]   string: UUID | Returns only change orders that were generated from the PCO with the provided ID, in UUID format. |
| filter[contractId]   array: string: uuid | Filters results to only include items associated with the specified contract IDs. Separate multiple IDs with commas. For example, `filter[contractId]=id1,id2`. <br>Use `filter[contractId]=blank` to return items not linked to any contract. |
| filter[mainContractId]   array: string: uuid | The Main Contract ID. Separate multiple IDs with commas. For example, `filter[mainContractId]=id1,id2`, or filter these items that are not linked to any main contract `filter[mainContractId]=blank`. |
| include   array: string | Include nested resources in the response. For example, `include=costItems` will return the related cost items with the change order. `include=attributes` will return custom attributes which represents the “properties” in the response. Possible values: `costItems`, `costItems[changeOrders]`, `attributes`, `comments`. |
| filter[budgetStatus]   array: string | Returns only the items that are linked to budgets that have the specified status codes. Separate multiple codes with commas. For example, `filter[budgetStatus]=draft,open`. Possible values `draft`, `open`, `submitted`, `accepted`, `approved`, `executed`, `rejected`. For more information about cost item budget statuses, see [Cost Item Statuses](https://help.autodesk.com/view/BUILD/ENU/?guid=Cost_Change_Order_Statuses#cost-item-statuses). |
| filter[costStatus]   array: string | Returns only the items that have the specified status codes. Separate multiple codes with commas. For example, `filter[budgetStatus]=draft,open`. Possible values `draft`, `open`, `pricing`, `proposed`, `accepted`, `approved`, `executed`, `rejected`. For more information about cost item cost statuses, see [Cost Item Statuses](https://help.autodesk.com/view/BUILD/ENU/?guid=Cost_Change_Order_Statuses#cost-item-statuses). |
| filter[lastModifiedSince]   string | Returns only items that were modified since the specified date and time, in ISO 8601 format. For example, `filter[lastModifiedSince]=2020-03-01T13:00:00Z`. |
| filter[externalSystem]   string | Filters results to only include items from the specified external ERP system. Use this to identify or search for items synchronized from a particular integrated system. For example, `filter[externalSystem]=Sage300`. <br>Max length: 255 |
| filter[externalId]   array: string | Filters results to only include items identified by the specified external ERP system IDs. Use this ID to track or correlate data with an integrated ERP system. Separate multiple IDs with commas. For example, `filter[externalId]=id1,id2`. |
| filter[createdAt]   string | Filters results by creation date using ISO 8601 format. Accepts a single date or a range using **lowerValue..upperValue**, **lowerValue..**, or **..upperValue** syntax. Range tests are always inclusive of their endpoints. For example, `filter[createdAt]=2020-10-31T14:48:00.000Z..2020-11-01T14:48:00.000Z`. |

### Response

## [HTTP Status Code Summary](#http-status-code-summary)

| 200   OK | Success. |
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
| id   string: UUID | Unique identifier of a change order, auto generated. |
| number   string | System-generated sequential number. <br>Max length: 255 |
| splitNumber   object | Not relevant |
| prefix   string | Not relevant |
| number   string | Not relevant |
| postfix   string | Not relevant |
| isFreeModify   boolean | Not relevant |
| name   string | The name of the Change Order <br>Max length: 1024 |
| description   string | The detail description of the Change Order. <br>Max length: 2048 |
| type   string,null | The type of the change order. It is customizable by the project admin. |
| scope   enum:string | The scope of the change order. Possible values: `out`, `in`, `tbd` , `budgetOnly`, `contingency`. |
| creatorId   string | The ID of the change order’s creator, a project user managed by BIM 360 Admin. |
| ownerId   string | The ID of the change order’s owner, a project user managed by BIM 360 Admin. |
| changedBy   string | The ID of the person who lastly changed the change order, a project user managed by BIM 360 Admin. |
| markupFormulaId   string | Not relevant |
| appliedBy   string,null | Not relevant |
| appliedAt   string,null | Not relevant |
| budgetStatus   string,null | The budget status of the PCO, RCO or OCO: Possible PCO statuses: [draft, open, submitted, accepted, approved, revising, executed, rejected, void]. Possible RCO statuses: [draft, open, submitted, revising, accepted, approved, executed, rejected]. Possible OCO statuses: [draft, open, inReview, submitted, revising, approved, executed, rejected]. Empty for an RFQ or SCO. The status of the change order should not be updated directly, but set by an action working on the change order. |
| costStatus   string,null | The cost status of the PCO, RFQ, or SCO: Possible PCO statuses: [draft, open, pricing, proposed, accepted, approved, executed, revising, rejected, void]. Possible RFQ statuses: [draft, open, pricing, proposed, accepted, revising, rejected]. Possible SCO statuses: [draft, open, inReview, sent, executed]. Empty for an RCO or OCO. The status of the change order should not be updated directly, but set by an action working on the change order. |
| estimated   number,string,null | Rough estimate of this change order without a quotation. |
| proposed   number,string,null | The quoted cost of the change order. |
| submitted   number,string,null | The amount sent to the owner for approval. |
| approved   number,string,null | The amount approved by the owner. |
| committed   number,string,null | The amount committed to the supplier. |
| quantity   number,null | Not relevant |
| unit   string | Not relevant |
| scopeOfWork   string | The scope of work of the change order. Tiptap formatted rich text (<https://tiptap.dev/introduction/>). |
| scheduleChange   number,null | The schedule change of the change order. |
| proposedRevisedCompletionDate   string,null | The proposed revised completion date of the change order. |
| note   string | The note to the change order. Tiptap formatted rich text (<https://tiptap.dev/introduction/>). |
| sourceId   string,null | The ID of the source of the RFQ, ususally the PCO ID. |
| externalId   string | The identifier assigned to an item in its original external ERP system. Use this ID to track and look up data within the integrated system. Note that this value comes from the item’s ID in the external system. <br>Max length: 255 |
| externalSystem   string | The name of the external ERP system integrated with Cost Management. Use this name to identify and search for data within the integrated system. <br>Max length: 255 |
| externalMessage   string | A message generated by the external ERP system that explains the sync status of the integration. For example, common values include `success` or `fail` to indicate the result of the integration operation. <br>Max length: 255 |
| lastSyncTime   datetime: ISO 8601 | The date and time when the item was last synchronized with the external ERP system. This value is updated by the external system and is in ISO 8601 format. |
| integrationState   string,null | The state of the item during the integration with the external ERP system (such as SignNow). An item can be a `budget`, `contract`, `main contract`, `main contract item`, `cost item`, `expense`, `expense item`, `change order`, or `schedule of value`. For more details, see [Integrate with External System](../how-to-docs/cost-integrate-with-external-system.md) tutorial. Possible values: <br>`locked`: the item is currently locked within the ERP system, preventing modifications until unlocked. To unlock and modify the item, use the relevant PATCH endpoint to set `integrationState` to `null`. For example, for a budget, call [PATCH budgets](http-cost-budgets-budgetId-PATCH.md). For a contract, call [PATCH contracts](http-cost-contracts-contractId-PATCH.md). For more details, see the [Help documentation](https://help.autodesk.com/view/BUILD/ENU/?guid=Integrated_and_Locked).<br>`integrated`: the item has been successfully added to the ERP system.<br>`failed`: the item encountered an error during the integration process and was not successfully added to the ERP system. For example, if a user tries to integrate `contracts` from an ERP system and the updates fail, the `integrationState` can be set to `failed`. Retry the sync process or analyze the issue if it continues to fail.<br>`null`: The item has not been integrated with the ERP system. This is default value.<br>For more information regarding integrations within the Cost Management system, see [Integrations in Cost Management](https://help.autodesk.com/view/BUILD/ENU/?guid=Cost_Integrations). |
| integrationStateChangedAt   string,null | The date and time that the item’s integration status was last changed. |
| integrationStateChangedBy   string,null | The user who last changed the integration status. This is the ID of a user managed by the BIM 360/Forma Admin. |
| createdAt   datetime: ISO 8601 | The date and time that the item was created, in ISO 8601 format. |
| updatedAt   datetime: ISO 8601 | The date and time that the item was last updated, in ISO 8601 format. |
| properties   array: object | The custom attributes of the change order. |
| name   string | Name of the custom attribute. Inherited from the custom attribute definition. |
| builtIn   boolean | A flag to indicate whether this is a pre-defined attribute or not. Inherited from the custom attribute definition. |
| position   number | The order of the custom attribute displayed in the BIM 360 Cost Management. Inherited from the custom attribute definition. |
| propertyDefinitionId   string: UUID | The ID of the custom attribute definition. This is the ID from `/properties`. |
| type   string | The type of the custom attribute. Inherited from the custom attribute definition. |
| value   string,array,null,number,boolean | The assigned value for this custom attribute instance. For `multi_option` attributes, this is an array of selected choice values; for all other types, it’s a single value matching the definition’s type. Can be null if the attribute is not set. |
| costItems   array: object | The cost items in the change order. |
| id   string | The system ID of the cost item. |
| includeMarkup   boolean,null | Used to indicate whether the cost items amounts estimated, proposed, submitted, approved, include the markups. |
| variableMarkupFormulaItems   array: object | The variables when apply markup formula. |
| id   string | The id of the markup formula item. |
| amount   number,string,null | The amount of the markup formula item. |
| companyId   string,null | The BIM360/Forma ID of the company. For RFQ & SCO it’s the supplier company. For OCO and OCO it’s the owner company. For PCO, when PCO acts as RFQ it’s the supplier company, when PCO asts as RCO it’s the owner company, otherwise it’s empty. |
| companyUid   string,null | The unique ID (UUID) of the company in this hub. Detailed company information can be retrieved using this UUID by calling [GET companies/:company_id](http-companies--company_id-GET.md) in the response. |
| architectCompanyId   string,null | The BIM360/Forma ID of the architecture firm. |
| architectCompanyUid   string,null | The unique ID (UUID) of the company in this hub. Detailed company information can be retrieved using this UUID by calling [GET companies/:company_id](http-companies--company_id-GET.md) in the response. |
| architectContactId   string,null | The BIM360/Forma ID of the primary contact at the architecture firm. |
| additionalCollaborators   array: object | The additional collaborator company and contacts. |
| companyId   string | The BIM360/Forma ID of the firm. |
| companyUid   string,null | The unique ID (UUID) of the company in this hub. Detailed company information can be retrieved using this UUID by calling [GET companies/:company_id](http-companies--company_id-GET.md) in the response. |
| contactIds   array: string | The BIM360/Forma user ID of the contacts in the firm. |
| contactId   string,null | Not relevant |
| contacts   array: string | Not relevant |
| sourceType   string,null | The type of entity from which the change order is created (e.g., RFI, Issue). |
| comments   array: object | The list of comments associated with the change order. |
| createdAt   string | The date and time when the comment was created, in ISO 8601 format. |
| content   string | The text content of the comment. |
| creatorId   string | The BIM 360/Forma user ID of the comment’s author. For details about the author, see [GET users](http-admin-projectsprojectId-users-GET.md). |

## [Example](#example)

Success.

### Request

```
curl -v 'https://developer.api.autodesk.com/cost/v1/containers/e94b9bc8-1775-4d76-9b1d-c613e120ccff/change-orders/pco?limit=100&sort=name,createdAt desc&filter[sourceId]=b6445638-ca68-4e3c-9160-15864de6b818&include=include=costItems,attributes,comments&filter[budgetStatus]=open&filter[costStatus]=open&filter[lastModifiedSince]=2020-03-01T13:00:00Z&filter[createdAt]=2020-10-31T14:48:00.000Z..2020-11-01T14:48:00.000Z' \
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
      "id": "97363960-9483-11e8-a7ec-7ddae203e404",
      "number": 1,
      "splitNumber": {
        "prefix": "INT-",
        "number": 1,
        "postfix": "-XYZ",
        "isFreeModify": false
      },
      "name": "Additional Slab Openings",
      "description": "Something about additional Slab Openings",
      "type": "Purchase Order",
      "scope": "in",
      "creatorId": "CED9LVTLHNXV",
      "ownerId": "CED9LVTLHNXV",
      "changedBy": "CED9LVTLHNXV",
      "markupFormulaId": "27634250-96df-11e8-bdd8-e9d2381ecf45",
      "appliedBy": "CED9LVTLHNXV",
      "appliedAt": "",
      "budgetStatus": "open",
      "costStatus": "open",
      "estimated": "1000.0000",
      "proposed": "1000.0000",
      "submitted": "1000.0000",
      "approved": "1000.0000",
      "committed": "1000.0000",
      "quantity": 1,
      "unit": "ls",
      "scopeOfWork": "",
      "scheduleChange": 0,
      "proposedRevisedCompletionDate": "2021-01-01",
      "note": "",
      "sourceId": "",
      "externalId": "10010-99-AB",
      "externalSystem": "Sage300",
      "externalMessage": "Success.",
      "lastSyncTime": "2019-09-05T01:00:12.989Z",
      "integrationState": "locked",
      "integrationStateChangedAt": "2019-09-05T01:00:12.989Z",
      "integrationStateChangedBy": "CED9LVTLHNXV",
      "createdAt": "2019-01-06T01:24:22.678Z",
      "updatedAt": "2019-09-05T01:00:12.989Z",
      "properties": [
        {
          "name": "Source Type",
          "builtIn": true,
          "position": 0,
          "propertyDefinitionId": "fc4a7581-7838-11e8-a467-7de33c3af32d",
          "type": "options",
          "value": "RFI"
        }
      ],
      "costItems": [
        {
          "id": "9e027d30-9483-11e8-a7ec-7ddae203e404",
          "includeMarkup": "false"
        }
      ],
      "variableMarkupFormulaItems": [
        {
          "id": "9e027d30-9483-11e8-a7ec-7ddae203e404",
          "amount": "1000.0000"
        }
      ],
      "companyId": "GF8XKPKWM38E",
      "companyUid": "683904a0-47ce-4146-ac2d-a3840f00e0f4",
      "architectCompanyId": "GF8XKPKWM38E",
      "architectCompanyUid": "683904a0-47ce-4146-ac2d-a3840f00e0f4",
      "architectContactId": "CED9LVTLHNXV",
      "additionalCollaborators": [
        {
          "companyId": "GF8XKPKWM38E",
          "companyUid": "683904a0-47ce-4146-ac2d-a3840f00e0f4",
          "contactIds": [
            "CED9LVTLHNXV"
          ]
        }
      ],
      "contactId": "CED9LVTLHNXV",
      "contacts": [
        "CED9LVTLHNXV"
      ],
      "sourceType": "RFI",
      "comments": [
        {
          "createdAt": "2025-06-24T11:59:47.819Z",
          "content": "Please attach the revised structural drawings before approval.",
          "creatorId": "CED9LVTLHNXV"
        }
      ]
    }
  ]
}

```

Show More
