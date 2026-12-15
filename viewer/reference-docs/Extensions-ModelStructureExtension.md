# ModelStructureExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/ModelStructureExtension/

---

Autodesk.Viewing.Extensions

# ModelStructureExtension

Adds a toolbar button for accessing the Model Browser panel.

Use its `activate()` method to open the Model Browser panel. The Model Browser is only available to 3D models.

The extension id is: `Autodesk.ModelStructure`

[GuiViewer3D](Viewing-GuiViewer3D.md) loads this extension by default.

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.ModelStructure')

```

---

# Methods

Invoked automatically when the extension is loaded.

Invoked automatically when the extension is unloaded.

Invoked after the Toolbar UI gets created. Adds toolbar button.

## [Parameters](#parameters)

| toolbar*   [Autodesk.Viewing.UI.ToolBar](UI-ToolBar.md) | toolbar instance. |
| --- | --- |

* Required

### activate()

Opens the Model Browser UI.

### deactivate()

Closes the Model Browser UI.

### isActive()

## [Returns](#returns)

| type | description |
| --- | --- |
| boolean | true when the panel is visible. |

### getPanel()

Gets the model structure panel instance.

## [Returns](#id1)

| type | description |
| --- | --- |
| [Autodesk.Viewing.UI.ModelStructurePanel](UI-ModelStructurePanel.md) | The panel instance, or null. |

### setModelStructurePanel(modelStructurePanel)

Sets the panel instance to open when clicking the toolbar button. Use the API to override the default panel with a custom one.

## [Parameters](#id2)

| modelStructurePanel*   [Autodesk.Viewing.UI.ModelStructurePanel](UI-ModelStructurePanel.md) | The model structure panel to use, or null. |
| --- | --- |

* Required

## [Returns](#id4)

| type | description |
| --- | --- |
| boolean | True if the panel, or null, was set successfully; false otherwise. |

### restoreDefaultPanel()

Removes custom panel and restores the default one.
