# LayerManagerExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/LayerManagerExtension/

---

Autodesk.Viewing.Extensions

# LayerManagerExtension

Use its `activate()` method to open the LayersPanel UI. Layers are usually present in 2D models, but some 3D models may support layers as well, for example: AutoCAD.

The extension id is: `Autodesk.LayerManager`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.LayerManager')

```

---

# Methods

Opens the Layers Panel UI.

Closes the Layers Panel UI.

Checks whether the Layers Panel UI is opened.

## [Returns](#returns)

| type | description |
| --- | --- |
| boolean | true if the Layers Panel UI is currently opened. |
