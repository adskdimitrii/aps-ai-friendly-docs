# ObjectTreeBuilder

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/ObjectTreeBuilder/

---

Autodesk.Viewing

# ObjectTreeBuilder

Transient builder for a static object-tree hierarchy. Accumulates nodes in plain JS maps, then [ObjectTreeBuilder#build](Viewing-ObjectTreeBuilder.md#build/) flattens them into an immutable [ObjectTree](Viewing-ObjectTree.md).

The resulting tree carries no instance membership. Node to instance lookup goes through InstanceCollection3D. See `ObjectTree#enumNodeInstances`.

## [new ObjectTreeBuilder(rootId, rootName)](#new-objecttreebuilder-rootid-rootname)

### Parameters

| rootId   number | dbId for the root node. Must be a non-zero int32. |
| --- | --- |
| rootName   string | Display name for the root node. |

# Methods

## [getRootId()](#getrootid)

### Returns

| type | description |
| --- | --- |
| number | dbId of the root node. |

## [createNode(dbId, parentDbId, name, nodeType)](#createnode-dbid-parentdbid-name-nodetype)

Adds a node to the hierarchy.

### Parameters

| dbId   number | dbId for the new node. Auto-allocated when undefined. |
| --- | --- |
| parentDbId*   number | dbId of an already-added parent node. |
| name   string |  |
| nodeType   [NODE_TYPE](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#NODE_TYPE/) |  |

* Required

### Returns

| type | description |
| --- | --- |
| number | The dbId of the new node. |

## [removeNode(dbId, options)](#removenode-dbid-options)

Removes a node from the hierarchy.

### Parameters

Expand all

| dbId*   number |  |
| --- | --- |
| options   object |  |
| recursive   boolean | Required to remove a node that has children. |

* Required

## [setNodeName(dbId, name)](#setnodename-dbid-name)

Sets the display name of a node.

### Parameters

| dbId*   number |  |
| --- | --- |
| name*   string |  |

* Required

## [setNodeType(dbId, nodeType)](#setnodetype-dbid-nodetype)

Sets the node type; only the low 3 type bits are affected.

### Parameters

| dbId*   number |  |
| --- | --- |
| nodeType*   [NODE_TYPE](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#NODE_TYPE/) |  |

* Required

## [setParent(dbId, newParentDbId)](#setparent-dbid-newparentdbid)

Reparents a node and its subtree. Cheap: this happens before the tree is frozen.

### Parameters

| dbId*   number |  |
| --- | --- |
| newParentDbId*   number |  |

* Required

## [fromObjectTree(tree)](#fromobjecttree-tree)

Seeds a builder from an existing [ObjectTree](Viewing-ObjectTree.md), so a new tree can be derived from it. The source tree is not modified.

### Parameters

| tree*   [ObjectTree](Viewing-ObjectTree.md) |  |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [ObjectTreeBuilder](Viewing-ObjectTreeBuilder.md) |  |

## [build()](#build)

Flattens the accumulated hierarchy into a packed, immutable [ObjectTree](Viewing-ObjectTree.md).

### Returns

| type | description |
| --- | --- |
| [ObjectTree](Viewing-ObjectTree.md) |  |
