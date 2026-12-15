# HyperlinkExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/HyperlinkExtension/

---

Autodesk.Viewing.Extensions

# HyperlinkExtension

Enhances 2D models by adding in-canvas tooltips that on click will navigate the user to another 2D or 3D model.

The extension id is: `Autodesk.Hyperlink`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.Hyperlink')

```

---

# Methods

Registers the hyperlink tool that will intercept pointer events to provide hyperlinks next to specific nodes in the model.

Unregisters the hyperlink tool.
