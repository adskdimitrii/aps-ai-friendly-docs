# SectionExtension (Deprecated)

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/SectionExtension/

---

Autodesk.Viewing.Extensions

# SectionExtension (Deprecated)

**Deprecated.** This extension is deprecated and will be removed in a future release. Use Autodesk.SmartSection instead.

The SectionExtension provides ways to cut the geometry using planes or a cube. The extension adds a toolbar button to access the feature.

The extension id is: `Autodesk.Section`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.Section')

```

---

# Methods

Toggles activeness of section planes.

## [Returns](#returns)

| type | description |
| --- | --- |
| boolean | Whether the section plane is active or not. |

### getSectionStyle()

Returns the current type of plane that will cut-though the geometry.

## [Returns](#id1)

| type | description |
| --- | --- |
| null, string | Either “X” or “Y” or “Z” or “BOX” or null. |

### setSectionStyle(style, preserveSection)

Sets the Section plane style.

## [Parameters](#parameters)

| style*   string | Accepted values are ‘X’, ‘Y’, ‘Z’ and ‘BOX’ (in Caps) |
| --- | --- |
| preserveSection   boolean | Whether sending the current style value resets the cut planes. |

* Required

### getState(viewerState)

Gets the extension state as a plain object. Invoked automatically by viewer.getState()

## [Parameters](#id2)

| viewerState*   object | Object to inject extension values. |
| --- | --- |

* Required

### restoreState(viewerState)

Restores the extension state from a given object. Invoked automatically by viewer.restoreState()

## [Parameters](#id3)

| viewerState*   object | Viewer state. |
| --- | --- |

* Required

## [Returns](#id4)

| type | description |
| --- | --- |
| boolean | True if restore operation was successful. |

### setSectionBox(box)

Set a section box around the passed in box. This method will also enable the section tool.

## [Parameters](#id5)

| box*   [Autodesk.Viewing.Math.Box3](Math-Box3.md) | used to set the section box. |
| --- | --- |

* Required

### setSectionPlane(normal, point, enableRotationGizmo)

Place a section plane on the Intersection. This method will also enable the section tool.

## [Parameters](#id6)

| normal*   [Autodesk.Viewing.Math.Vector3](Math-Vector3.md) | plane normal. |
| --- | --- |
| point*   [Autodesk.Viewing.Math.Vector3](Math-Vector3.md) | position to place the plane. |
| enableRotationGizmo* |  |

* Required

### activate(mode)

Activates a section plane for user to interact with. It performs the same action as the UI button.

## [Parameters](#id8)

| mode*   string | Accepted values are ‘x’, ‘y’, ‘z’ and ‘box’ (in lowercase) |
| --- | --- |

* Required

## [Returns](#id9)

| type | description |
| --- | --- |
| boolean | true if the activation was successful. |

### deactivate(keepCutPlanes)

Removes the section plane/box from the 3D canvas.

## [Parameters](#id10)

| keepCutPlanes* | keep existing cut planes when deactivating the tool. Default is false. |
| --- | --- |

* Required

## [Returns](#id11)

| type | description |
| --- | --- |
| boolean | returns true if deactivated, false otherwise. |
