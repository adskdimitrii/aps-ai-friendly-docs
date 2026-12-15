# ZoomWindow

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/ZoomWindow/

---

Autodesk.Viewing.Extensions

# ZoomWindow

Extends the dolly (zoom) button on the toolbar with a tool for end users to specify a rectangular section for the camera to zoom into and adjust accordingly.

The extension id is: `Autodesk.Viewing.ZoomWindow`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.Viewing.ZoomWindow')

```

---

# Methods

Activates either ZoomWindow or dolly/zoom tool.

## [Parameters](#parameters)

| mode   string | Either ‘zoomwindow’ or ‘dolly’ |
| --- | --- |

### deactivate()

Deactivates the tool and resets the navigation tool.
