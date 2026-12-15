# MinimapExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/MinimapExtension/

---

Autodesk.Viewing.Extensions

# MinimapExtension

Provides a 2d Minimap to show the view of the current document.

The extension id is: `Autodesk.BIM360.Minimap`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.BIM360.Minimap')

```

---

# Methods

Load the minimap extension.

## [Returns](#returns)

| type | description |
| --- | --- |
| boolean | True if minimap extension is loaded successfully. |

### unload()

Unload the minimap extension.

## [Returns](#id1)

| type | description |
| --- | --- |
| boolean | True if minimap extension is unloaded successfully. |

### onCameraChange(withTransition)

Occurs when camera changes

## [Parameters](#parameters)

| withTransition*   boolean | True if cameara changed with a transition. |
| --- | --- |

* Required

### destroyUI()

Destroys minimap’s UI
