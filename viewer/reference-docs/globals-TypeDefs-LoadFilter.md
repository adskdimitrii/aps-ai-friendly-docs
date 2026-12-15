# LoadFilter

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/globals/TypeDefs/LoadFilter/

---

Type Definitions

# LoadFilter

Load-time filter for selective loading, passed as [LoadOptions](globals-TypeDefs-LoadOptions.md) `filter`. See the Selective Loading developer guide for the query languages.

# Properties

| spatial_query   Object | Spatial condition, e.g. `{ "$encloses": [ { "aabox": [ minX, minY, minZ, maxX, maxY, maxZ ] } ] }`. |
| --- | --- |
| property_query   Object | Property condition, e.g. `{ "$notnull": "s.props.p20d8441e" }`. |
| spatial_behavior   ‘immediate’, ‘fast’, ‘exact’ | When to evaluate the spatial query during loading: ‘immediate’ per fragment using preliminary bounds, ‘fast’ once the fragment list is complete, ‘exact’ once the bounding volume hierarchy with accurate bounds is available. |
| root_condition   ‘and’, ‘or’ | Whether objects must pass both or either of spatial_query and property_query. |
