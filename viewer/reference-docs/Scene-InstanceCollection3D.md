# InstanceCollection3D

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/InstanceCollection3D/

---

Autodesk.Viewing.Scene

# InstanceCollection3D

Represents the full list of all instances of a model, and provides functions to access and manipulate them.

## [new InstanceCollection3D()](#new-instancecollection3d)

# Methods

## [setVisibilityState(instanceId, state)](#setvisibilitystate-instanceid-state)

Set the visibility state (Visible, Hidden, Ghosted) of an instance.

### Parameters

| instanceId*   number |  |
| --- | --- |
| state*   [VisibilityState](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#VisibilityState/) |  |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | Whether this value changed |

## [getVisibilityState(instanceId)](#getvisibilitystate-instanceid)

Returns the visibility state (Visible, Hidden, Ghosted) of an instance.

### Parameters

| instanceId*   number |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [VisibilityState](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#VisibilityState/) | The visibility state of the instance. |

## [setHighlighted(instanceId, value)](#sethighlighted-instanceid-value)

Set the highlighted state of an instance.

### Parameters

| instanceId*   number |  |
| --- | --- |
| value*   boolean | Whether the instance should be highlighted or not. |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | Whether the flag has changed |

## [setThemingColor(dbId, color)](#setthemingcolor-dbid-color)

Applies a theming color that is blended with the final instance color.

### Parameters

| dbId*   number |  |
| --- | --- |
| color   [Vector4](Math-Vector4.md) | theming color (in xyz) and intensity (in w). All components in [0,1]. Set to undefined for ‘no theming’ |

* Required

## [registerMaterialChangedCallback(callback)](#registermaterialchangedcallback-callback)

Registers a callback that is invoked when the material of an instance is changed.

### Parameters

| callback*   [MaterialChangedCallback](globals-TypeDefs-MaterialChangedCallback.md) | The callback to invoke on the event. |
| --- | --- |

* Required

## [removeMaterialChangedCallback(callback)](#removematerialchangedcallback-callback)

Deregisters a callback that has previously been registered via `registerMaterialChangedCallback`.

### Parameters

| callback*   [MaterialChangedCallback](globals-TypeDefs-MaterialChangedCallback.md) | The callback to deregister. |
| --- | --- |

* Required

## [registerThemingColorChangedCallback(callback)](#registerthemingcolorchangedcallback-callback)

Registers a callback that is invoked when the theming color of an instance is changed.

### Parameters

| callback*   [ThemingColorChangedCallback](globals-TypeDefs-ThemingColorChangedCallback.md) | The callback to invoke on the event. |
| --- | --- |

* Required

## [removeThemingColorChangedCallback(callback)](#removethemingcolorchangedcallback-callback)

Deregisters a callback that has previously been registered via `registerThemingColorChangedCallback`.

### Parameters

| callback*   [ThemingColorChangedCallback](globals-TypeDefs-ThemingColorChangedCallback.md) | The callback to deregister. |
| --- | --- |

* Required

## [registerHighlightingChangedCallback(callback)](#registerhighlightingchangedcallback-callback)

Registers a callback that is invoked when the highlighting of an instance is changed.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) | The callback to invoke on the event. |
| --- | --- |

* Required

## [removeHighlightingChangedCallback(callback)](#removehighlightingchangedcallback-callback)

Deregisters a callback that has previously been registered via `registerHighlightingChangedCallback`.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) | The callback to deregister. |
| --- | --- |

* Required

## [registerVisibilityDirtyCallback(callback)](#registervisibilitydirtycallback-callback)

Registers a callback that is invoked when the visibility of any instance changes.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) | The callback to invoke on the event. |
| --- | --- |

* Required

## [removeVisibilityDirtyCallback(callback)](#removevisibilitydirtycallback-callback)

Deregisters a callback that has previously been registered via `registerVisibilityDirtyCallback`.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) | The callback to deregister. |
| --- | --- |

* Required

## [getMaterial(instanceId)](#getmaterial-instanceid)

Returns the material for a specific instance.

### Parameters

| instanceId*   number |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [UnlitMaterial](Scene-UnlitMaterial.md), [StandardMaterial](Scene-StandardMaterial.md), [LineMaterial](Scene-LineMaterial.md), [PointsMaterial](Scene-PointsMaterial.md), [InternalMaterial](Scene-InternalMaterial.md), undefined | The material for the given instance, or undefined if no material is currently assigned to the instance. |

## [getGeometry(instanceId)](#getgeometry-instanceid)

Returns the geometry for a specific instance.

### Parameters

| instanceId*   number |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md), undefined | The geometry for the given instance, or undefined no geometry is currently assigned to the instance. |

## [setMaterial(instanceId, material)](#setmaterial-instanceid-material)

Sets the material for a specific instance.

### Parameters

- instanceId*number
- material*[UnlitMaterial](Scene-UnlitMaterial.md), [StandardMaterial](Scene-StandardMaterial.md), [LineMaterial](Scene-LineMaterial.md), [PointsMaterial](Scene-PointsMaterial.md), [InternalMaterial](Scene-InternalMaterial.md) The material to set for the given instance.

* Required

### Returns

| type | description |
| --- | --- |
| boolean | true, if the material was successfully set |

## [getMaxIndex()](#getmaxindex)

Returns the highest instance id in the collection, or -1 if it is empty. Every instance has an id in [0, getMaxIndex()].

Note that `remove()` does not decrease this, so that ids stay stable. To get the number of instances that are still present, count them.

### Returns

| type | description |
| --- | --- |
| number | The highest instance id. |

## [getDbId(instanceId)](#getdbid-instanceid)

Returns the dbId of a specific instance.

### Parameters

| instanceId*   number |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The dbId of the given instance. |

## [setDbId(instanceId, dbId)](#setdbid-instanceid-dbid)

Assigns the dbId to an instance. Selecting, hiding or isolating the dbId affects the instance only if the dbId is a node of the model’s object tree.

### Parameters

| instanceId*   number | The instance to assign. |
| --- | --- |
| dbId   number | If omitted, clears the dbId. |

* Required

## [getTransformWorld(instanceId, target)](#gettransformworld-instanceid-target)

Get the world transform of an instance.

### Parameters

| instanceId*   number |  |
| --- | --- |
| target*   [Matrix4](Math-Matrix4.md) | Target matrix to receive the result. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | The world matrix. |

## [getWorldBounds(instanceId, target)](#getworldbounds-instanceid-target)

Returns the world bounding box of an instance.

### Parameters

| instanceId*   number |  |
| --- | --- |
| target*   [Box3](Math-Box3.md) | result is saved here |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | The world bounding box of the instance. |

## [registerTransformChangedCallback(callback)](#registertransformchangedcallback-callback)

Registers a callback that is invoked when the transform of an instance is changed. Important: This is to get notified about individual instance changes, it does not fire when the model matrix changes.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) | The callback to invoke on the event. |
| --- | --- |

* Required

## [removeTransformChangedCallback(callback)](#removetransformchangedcallback-callback)

Deregisters a callback that has previously been registered via `registerTransformChangedCallback`.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) | The callback to deregister. |
| --- | --- |

* Required

## [registerInstancesAddedCallback(callback)](#registerinstancesaddedcallback-callback)

Registers a callback that is invoked when instances are added via `add()`.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) |  |
| --- | --- |

* Required

## [removeInstancesAddedCallback(callback)](#removeinstancesaddedcallback-callback)

Deregisters a callback previously registered via `registerInstancesAddedCallback`.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) |  |
| --- | --- |

* Required

## [registerInstancesRemovedCallback(callback)](#registerinstancesremovedcallback-callback)

Registers a callback that is invoked when instances are removed via `remove()`.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) |  |
| --- | --- |

* Required

## [removeInstancesRemovedCallback(callback)](#removeinstancesremovedcallback-callback)

Deregisters a callback previously registered via `registerInstancesRemovedCallback`.

### Parameters

| callback*   [InstancesCallback](globals-TypeDefs-InstancesCallback.md) |  |
| --- | --- |

* Required

## [registerGeometryChangedCallback(callback)](#registergeometrychangedcallback-callback)

Registers a callback that is invoked when the geometry of an instance is changed via `setGeometry()`.

### Parameters

| callback*   [GeometryChangedCallback](globals-TypeDefs-GeometryChangedCallback.md) |  |
| --- | --- |

* Required

## [removeGeometryChangedCallback(callback)](#removegeometrychangedcallback-callback)

Deregisters a callback previously registered via `registerGeometryChangedCallback`.

### Parameters

| callback*   [GeometryChangedCallback](globals-TypeDefs-GeometryChangedCallback.md) |  |
| --- | --- |

* Required

## [setUsageHint(hint)](#setusagehint-hint)

Sets how often the instances are expected to change. Defaults to `Static` for loaded models and `Dynamic` for programmatically created models.

### Parameters

| hint*   [UsageHint](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#UsageHint/) |  |
| --- | --- |

* Required

## [getUsageHint()](#getusagehint)

Gets how often the instances are expected to change.

### Returns

| type | description |
| --- | --- |
| [UsageHint](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#UsageHint/) | The usage hint set via [InstanceCollection3D#setUsageHint](Scene-InstanceCollection3D.md#setUsageHint/). |

## [add(geometry, material, transform, bbox, dbId)](#add-geometry-material-transform-bbox-dbid)

Add a new instance using the given geometry, materials and transform. If the geometry and material are not already in the model, they will be added. This transfers ownership of the geometry and material to the instance collection and the objects can change in the process.

Works on loaded and programmatically created models. On a loaded model, adding an instance reduces rendering performance until the model is optimized again, shortly after the last change. See [InstanceCollection3D#setUsageHint](Scene-InstanceCollection3D.md#setUsageHint/).

Ids of loaded instances are never reused. The id of an instance removed after being added can be returned again.

### Parameters

| geometry*   [BufferGeometry](Scene-BufferGeometry.md) | The geometry of the instance. |
| --- | --- |
| material*   [Material](globals-TypeDefs-Material.md), [InternalMaterial](Scene-InternalMaterial.md) | The material of the instance. |
| transform   [Matrix4](Math-Matrix4.md) | The transformation matrix of the instance. If not provided, it will be set to the identity matrix. |
| bbox   [Box3](Math-Box3.md) | The bounding box of the instance relative to the model, if not provided, it will be computed. |
| dbId   number | The dbId to assign to the instance. Same as calling [#setDbId](#setDbId/) after adding. |

* Required

### Returns

| type | description |
| --- | --- |
| number | The id of the new instance, -1 if the instance could not be added. |

## [remove(instanceIds)](#remove-instanceids)

Removes the instances from the collection. Unused geometries remain in the model and need to be removed manually.

Works on loaded and programmatically created models. Removing does not decrease `getMaxIndex()`, and only ids of added instances can be reused by a later `add()`.

### Parameters

| instanceIds*   number, Array.<number> | The id or ids of instances to remove. |
| --- | --- |

* Required

## [addMaterial(material)](#addmaterial-material)

Add a material that can be referenced by an instance in the model. This transfers ownership of the material to the instance collection and the object can change in the process. A material is only added once and ignored after that.

### Parameters

| material*   [Material](globals-TypeDefs-Material.md), [InternalMaterial](Scene-InternalMaterial.md) | The material to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Material](globals-TypeDefs-Material.md), [InternalMaterial](Scene-InternalMaterial.md), null | The added material, or null if it could not be added because it is still in use by another model. |

## [addGeometry(geometry)](#addgeometry-geometry)

Adds a new geometry to the model and computes its bounding box if it is not already computed. This transfers ownership of the geometry to the instance collection and the object can change in the process. The geometry is only added once and ignored after that.

### Parameters

| geometry*   [BufferGeometry](Scene-BufferGeometry.md) |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md), null | The geometry. null if the geometry already belongs to another model. |

## [setGeometry(instanceId, geometry)](#setgeometry-instanceid-geometry)

Set the geometry of an instance. It will replace the current instance geometry with the new one. If not already added, the geometry will be added to the collection.

### Parameters

| instanceId*   number | The id of the instance to set the geometry of. |
| --- | --- |
| geometry*   [BufferGeometry](Scene-BufferGeometry.md) | The geometry to set. |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | true, if the geometry was successfully set |

## [getTransformLocal(instanceId, target)](#gettransformlocal-instanceid-target)

Get the model local transform of an instance.

### Parameters

| instanceId*   number | The id of the instance to get the transform of. |
| --- | --- |
| target*   [Matrix4](Math-Matrix4.md) | The matrix to store the transform in. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | The transform of the instance. |

## [setTransformWorld(instanceId, transform)](#settransformworld-instanceid-transform)

Set the world transform of an instance.

### Parameters

| instanceId*   number | The id of the instance to set the transform of. |
| --- | --- |
| transform*   [Matrix4](Math-Matrix4.md) | The world transform to set. |

* Required

## [setTransformLocal(instanceId, transform)](#settransformlocal-instanceid-transform)

Set the model local transform of an instance.

### Parameters

| instanceId*   number | The id of the instance to set the transform of. |
| --- | --- |
| transform*   [Matrix4](Math-Matrix4.md) | The local transform to set. |

* Required

## [getSceneGraph(create)](#getscenegraph-create)

Returns the scene graph root node for the model. If `create` is true and the scene graph does not exist, it will be created.

### Parameters

| create   boolean | Whether to create the scene graph if it doesn’t exist. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Node3D](Scene-Node3D.md), null | The scene graph root node. `null` if the scene graph is not created. |
