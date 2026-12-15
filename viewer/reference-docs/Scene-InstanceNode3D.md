# InstanceNode3D

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/InstanceNode3D/

---

Autodesk.Viewing.Scene

# InstanceNode3D
> Extends [Autodesk.Viewing.Scene.Node3D](Scene-Node3D.md)

Scene graph node that represents a single geometry instance.

## [new InstanceNode3D(geometry, material)](#new-instancenode3d-geometry-material)

Creates a new detached instance node based on the given geometry and material. The instance is created in the model when the node is added to an attached scene graph.

### Parameters

- geometry[BufferGeometry](Scene-BufferGeometry.md)
- material[Material](globals-TypeDefs-Material.md), [InternalMaterial](Scene-InternalMaterial.md)

# Properties

| instanceId   number, null | The instance ID in the instance collection, or `null` while detached. |
| --- | --- |
| parent   [Node3D](Scene-Node3D.md), null | Parent node in the scene graph, or `null` for the root. |
| children   Array.<Node3D> | Direct child nodes. |
| position   [Vector3](Math-Vector3.md) | Local position relative to the parent. |
| quaternion   [Quaternion](Math-Quaternion.md) | Local rotation relative to the parent. |
| scale   [Vector3](Math-Vector3.md) | Local scale relative to the parent. |

# Methods

## [getTransformWorld(target)](#gettransformworld-target)

Reads the world transform matrix into the optional target matrix. When attached, reads from the instance collection (source of truth). When detached, copies from detached state.

### Parameters

| target   [Matrix4](Math-Matrix4.md) | Matrix to write into. Recommended for allocation-free reads. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | The target filled with the world matrix, or a new matrix if no target is provided. |

## [getVisibilityState()](#getvisibilitystate)

### Returns

| type | description |
| --- | --- |
| [VisibilityState](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#VisibilityState/) | The visibility state. |

## [setVisibilityState(value)](#setvisibilitystate-value)

Sets the visibility state for this node and its descendants.

### Parameters

| value*   [VisibilityState](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#VisibilityState/) |  |
| --- | --- |

* Required

## [getMaterial()](#getmaterial)

### Returns

| type | description |
| --- | --- |
| [Material](globals-TypeDefs-Material.md), [InternalMaterial](Scene-InternalMaterial.md) | The material of the instance represented by this node. |

## [setMaterial(material)](#setmaterial-material)

Sets material on the instance represented by this node.

### Parameters

| material*   [Material](globals-TypeDefs-Material.md), [InternalMaterial](Scene-InternalMaterial.md) |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | true, if the material was successfully set |

## [getGeometry()](#getgeometry)

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md) | The geometry of the instance represented by this node. |

## [setGeometry(geometry)](#setgeometry-geometry)

Sets the geometry of the instance represented by this node.

### Parameters

| geometry*   [BufferGeometry](Scene-BufferGeometry.md) |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | true, if the geometry was successfully set |

## [updateTransformWorld(force)](#updatetransformworld-force)

Updates the world transform matrix for this node and writes it to the represented instance. Computations are performed immediately and propagated to all affected descendants.

### Parameters

| force   boolean | If true, forces update regardless of the dirty flag. |
| --- | --- |

## [fromInstance(instanceId, modelOrParentNode)](#frominstance-instanceid-modelorparentnode)

Static method to create a new node from an existing instance in the instance collection.

### Parameters

| instanceId*   number |  |
| --- | --- |
| modelOrParentNode*   [Model](Viewing-Model.md), [Node3D](Scene-Node3D.md) | Parent node to which the new node is added. If a model is provided, the new node is added to the scene graph root. |

* Required

### Returns

| type | description |
| --- | --- |
| [InstanceNode3D](Scene-InstanceNode3D.md) | The new node. |

## [getTransformLocal(target)](#gettransformlocal-target)

Computes the local transform matrix for this node.

### Parameters

| target   [Matrix4](Math-Matrix4.md) | Matrix to write into. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | The target filled with the local matrix, or a new matrix if no target is provided. |

## [markDirty()](#markdirty)

Marks this node as needing a world matrix update. Call this after modifying `position`, `quaternion`, or `scale` when using dirty tracking.

## [isAttached()](#isattached)

### Returns

| type | description |
| --- | --- |
| boolean | True if the node is attached to a model’s instance collection, false otherwise. |

## [remove(children)](#remove-children)

Removes the given child nodes from this node and from the instance collection.

### Parameters

| children*   [Node3D](Scene-Node3D.md), Array.<Node3D> |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Node3D](Scene-Node3D.md) | A reference to this node. |

## [removeFromParent()](#removefromparent)

Removes this node from its parent and the instance collection.

### Returns

| type | description |
| --- | --- |
| [Node3D](Scene-Node3D.md) | A reference to this node. |

## [traverse(callback)](#traverse-callback)

Traverses this node and its descendants and calls the callback for each node.

### Parameters

| callback*   [NodeTraverseCallback](globals-TypeDefs-NodeTraverseCallback.md) | Called once for this node and each descendant. |
| --- | --- |

* Required

## [add(children)](#add-children)

Adds child nodes. If a child already has a parent, it is removed from that parent first. Uninitialized children are attached to this node’s instance collection.

### Parameters

| children*   [Node3D](Scene-Node3D.md), Array.<Node3D> |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Node3D](Scene-Node3D.md) | A reference to this node. |

## [clear()](#clear)

Removes all children from this node.

### Returns

| type | description |
| --- | --- |
| [Node3D](Scene-Node3D.md) | A reference to this node. |
