# RevisionComponent

Source: https://aps.autodesk.com/en/docs/aecdatamodel/reference/objects/revisioncomponent/

---

Objects

# RevisionComponent

[](https://graphql.org/)

Component representing author client info for extensibility properties

## [Fields](#fields)

| componentType*   [ComponentType!](objects-componenttype.md) `non-null` | Type of the component |
| --- | --- |
| lastModifiedByClient   [AuthoringClient](objects-authoringclient.md) | Client information of who authored the entity. |

* Required

## [Implements](#implements)

| Usage | Used By | Description |
| --- | --- | --- |
| Interface | [ECSComponent](https://aps.autodesk.com/en/docs/aecdatamodel/v1/reference/interfaces/ecscomponent/) | Represents a component |
