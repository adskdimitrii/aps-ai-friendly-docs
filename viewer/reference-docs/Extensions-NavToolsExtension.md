# NavToolsExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/NavToolsExtension/

---

Autodesk.Viewing.Extensions

# NavToolsExtension

Adds toolbar buttons to Orbit, Pan and Dolly. It also adds camera interaction buttons for Fit to View, Focal Length and Roll

The extension id is: `Autodesk.DefaultTools.NavTools`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.DefaultTools.NavTools')

```

---

# Methods

Performs the corresponding button action.

## [Parameters](#parameters)

| mode*   string | one of the supported modes, see getModes(). |
| --- | --- |

* Required

### deactivate()

Deactivates the current mode and activates the default viewer’s navigation tool.

## [Returns](#returns)

| type | description |
| --- | --- |
| boolean | true when deactivation is successful. |

### isActive(mode)

Checks whether a specific supported mode is currently active.

## [Parameters](#id1)

| mode*   string | one of the supported modes. |
| --- | --- |

* Required

## [Returns](#id2)

| type | description |
| --- | --- |
| boolean | true is the mode queried is currently active. |
