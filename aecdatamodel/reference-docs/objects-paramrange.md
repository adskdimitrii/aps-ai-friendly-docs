# ParamRange

Source: https://aps.autodesk.com/en/docs/aecdatamodel/reference/objects/paramrange/

---

Objects

# ParamRange

[](https://graphql.org/)

Represents the Parameter Range.

## [Fields](#fields)

| low*   [Float!](scalars.md) `non-null` | The lower bound of the parameter range. |
| --- | --- |
| high*   [Float!](scalars.md) `non-null` | The upper bound of the parameter range. |
| type*   [Int!](scalars.md) `non-null` | The type of the parameter range. |

* Required

## [Where Used](#where-used)

| Usage | Used By | Description |
| --- | --- | --- |
| Field Of | [Bcurve](objects-bcurve.md) | Represents a BCurve geometry. |
| Field Of | [Circle](objects-circle.md) | Represents a circle geometry |
| Field Of | [Ellipse](objects-ellipse.md) | Represents an Ellipse geometry |
| Field Of | [Line](objects-line.md) | Represents a Line geometry |
| Field Of | [Polyline](objects-polyline.md) | Represents a polyline geometry. |
