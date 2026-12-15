# FullScreenExtension (Deprecated)

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/FullScreenExtension/

---

Autodesk.Viewing.Extensions

# FullScreenExtension (Deprecated)

**Deprecated.** This extension is deprecated and will be removed in a future release.

Use its `activate()` method to enter fullscreen mode. It performs the same action as the toolbar’s fullscreen button.

The extension id is: `Autodesk.FullScreen`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.FullScreen')

```

---

# Methods

Loads the extension.

## [Returns](#returns)

| type | description |
| --- | --- |
| boolean | True if the load was successful. |

### activate()

Enters fullscreen mode.

### deactivate()

Exits fullscreen mode.
