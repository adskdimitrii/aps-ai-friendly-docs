# PropertiesManagerExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/PropertiesManagerExtension/

---

Autodesk.Viewing.Extensions

# PropertiesManagerExtension

Use its `activate()` method to open the Properties UI.

The extension id is: `Autodesk.PropertiesManager`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.PropertiesManager')

```

---

# Methods

Invoked when the extension gets loaded.

## [Returns](#returns)

| type | description |
| --- | --- |
| boolean | true when the extension loaded successfully. |

### unload()

Invoked when the extension gets unloaded.

### activate()

Opens the Properties UI.

### deactivate()

Closes the Properties UI.

### isActive()

## [Returns](#id1)

| type | description |
| --- | --- |
| boolean | true is the properties panel is open. |

### setPanel(propertyPanel)

Overrides the property panel instance.

## [Parameters](#parameters)

| propertyPanel* |  |
| --- | --- |

* Required

## [Returns](#id2)

| type | description |
| --- | --- |
| boolean | True if the panel or null was set successfully, and false otherwise. |

### setDefaultPanel()

Resets the panel to its default instance.

### getPanel()

Gets the property panel instance.

## [Returns](#id3)

| type | description |
| --- | --- |
| object | The panel instance. |
