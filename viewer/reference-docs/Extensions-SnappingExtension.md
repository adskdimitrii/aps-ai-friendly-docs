# SnappingExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/SnappingExtension/

---

Autodesk.Viewing.Extensions

# SnappingExtension

Utility extension that provides access to the [Snapper](Snapping-Snapper.md) tool.

The extension id is: `Autodesk.Snapping`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.Snapping')

```

---

# Methods

Load the extension.

## [Returns](#returns)

| type | description |
| --- | --- |
| Promise | that resolves when dependent extension finishes loading. |

### unload()

Unloads the extension. It does not unload dependent extensions.

## [Returns](#id1)

| type | description |
| --- | --- |
| boolean | Always returns true |

### activate()

Unused method.

## [Returns](#id2)

| type | description |
| --- | --- |
| boolean | Always returns true |

### deactivate()

Unused method.

## [Returns](#id3)

| type | description |
| --- | --- |
| boolean | Always returns false |
