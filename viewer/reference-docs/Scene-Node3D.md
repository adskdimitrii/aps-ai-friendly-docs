# Node3D

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/Node3D/

---

Autodesk.Viewing.Scene

# Node3D

Basic node type for the scene graph. Use [Node3D](Scene-Node3D.md) as a transform-only parent (e.g. a joint or pivot) and [InstanceNode3D](Scene-InstanceNode3D.md) for nodes that represent rendered geometry instances.

## [new Node3D()](#new-node3d)

Creates a transform-only scene graph node.

# Properties

| parent   [Node3D](Scene-Node3D.md), null | Parent node in the scene graph, or `null` for the root. |
| --- | --- |
| children   Array.<Node3D> | Direct child nodes. |
| position   [Vector3](Math-Vector3.md) | Local position relative to the parent. |
| quaternion   [Quaternion](Math-Quaternion.md) | Local rotation relative to the parent. |
| scale   [Vector3](Math-Vector3.md) | Local scale relative to the parent. |

# Methods

## [getTransformLocal(target)](#gettransformlocal-target)

Computes the local transform matrix for this node.

### Parameters

| target   [Matrix4](Math-Matrix4.md) | Matrix to write into. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | The target filled with the local matrix, or a new matrix if no target is provided. |

## [getTransformWorld(target)](#gettransformworld-target)

Reads the world transform matrix into target. If no target is provided, returns a new matrix. Subclasses (e.g. [InstanceNode3D](Scene-InstanceNode3D.md)) override this to read from external storage.

### Parameters

| target   [Matrix4](Math-Matrix4.md) | Matrix to write into. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | The target filled with the world matrix, or a new matrix if no target is provided. |

## [setVisibilityState(value)](#setvisibilitystate-value)

Sets the visibility state for this node and its descendants.

### Parameters

| value*   [VisibilityState](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#VisibilityState/) |  |
| --- | --- |

* Required

## [getVisibilityState()](#getvisibilitystate)

### Returns

| type | description |
| --- | --- |
| [VisibilityState](https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/#VisibilityState/) | The visibility state. |

## [markDirty()](#markdirty)

Marks this node as needing a world matrix update. Call this after modifying `position`, `quaternion`, or `scale` when using dirty tracking.

## [updateTransformWorld(force)](#updatetransformworld-force)

Updates the world transform matrix for this node and its descendants. Computations are performed immediately. Subtrees with no dirty nodes are skipped.

### Parameters

| force   boolean | If true, forces update regardless of the dirty flag. |
| --- | --- |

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
