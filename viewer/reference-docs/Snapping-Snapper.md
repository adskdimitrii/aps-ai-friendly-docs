# Snapper

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Snapping/Snapper/

---

Autodesk.Viewing.Extensions.Snapping

# Snapper

## [new Snapper(viewer, options)](#new-snapper-viewer-options)

A tool that lets users attach pointer events to vertices and edges. It supports 2D and 3D models.

### Parameters

| viewer*   [Viewer3D](Viewing-Viewer3D.md) | Viewer instance |
| --- | --- |
| options*   object | Configurations for the extension |

* Required

# Methods

## [isActive()](#isactive)

### Returns

| type | description |
| --- | --- |
| boolean | true when the tool is active |

## [activate()](#activate)

Starts intercepting pointer events. Invoked automatically by the [ToolController](Viewing-ToolController.md).

## [deactivate()](#deactivate)

Stops intercepting pointer events. Invoked automatically by the [ToolController](Viewing-ToolController.md).

## [getSnapResult()](#getsnapresult)

### Returns

| type | description |
| --- | --- |
| [SnapResult](MeasureCommon-SnapResult.md) | The snapping status of the last pointer event performed. |

## [isSnapped()](#issnapped)

Checks whether the tool’s last update resulted on a snap.

### Returns

| type | description |
| --- | --- |
| boolean | true when the last pointer event got snapped. |

## [snapping3D(result)](#snapping3d-result)

3D Snapping

### Parameters

| result* | Result of Hit Test. |
| --- | --- |

* Required

## [snapping2D(hitResult, options)](#snapping2d-hitresult-options)

Snap to a 2D model.

### Parameters

Expand all

| hitResult*   object | a result of a ray intersection. |
| --- | --- |
| options   object | Options object. |
| enumSegments   function | Enumerates all segments within a given bbox in model-space. |

* Required
