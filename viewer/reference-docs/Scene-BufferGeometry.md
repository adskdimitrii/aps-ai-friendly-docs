# BufferGeometry

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/BufferGeometry/

---

Autodesk.Viewing.Scene

# BufferGeometry

## [new BufferGeometry()](#new-buffergeometry)

Constructs a new BufferGeometry.

# Methods

## [clone()](#clone)

Clones the geometry.

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md) | The cloned geometry. |

## [computeBoundingBox()](#computeboundingbox)

Computes the axis-aligned bounding box of the geometry.

## [computeBoundingSphere()](#computeboundingsphere)

Computes the bounding sphere of the geometry.

## [setAttribute(name, attribute)](#setattribute-name-attribute)

Sets a named vertex attribute.

### Parameters

| name*   string | Attribute name: ‘position’, ‘normal’, ‘uv’, ‘color’. |
| --- | --- |
| attribute*   [BufferAttribute](Scene-BufferAttribute.md) | A BufferAttribute wrapping the vertex data. |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md) | this |

## [getAttribute(name)](#getattribute-name)

Returns the BufferAttribute for a named attribute. Before commit, returns the original BufferAttribute. After commit, the BufferAttribute data has been processed and might differ from the original.

### Parameters

| name*   string | Attribute name. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferAttribute](Scene-BufferAttribute.md), null |  |

## [hasAttribute(name)](#hasattribute-name)

Returns true if the named attribute is set.

### Parameters

| name*   string | Attribute name. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [getVertexCount()](#getvertexcount)

Number of vertices, derived from position attribute or interleaved buffer.

### Returns

| type | description |
| --- | --- |
| number |  |

## [setInterleavedBuffer(data, stride, layout)](#setinterleavedbuffer-data-stride-layout)

Sets a pre-interleaved vertex buffer with attribute layout. Mutually exclusive with setAttribute() — mixing the two throws.

### Parameters

| data*   Float32Array | Interleaved vertex buffer. |
| --- | --- |
| stride*   number | Number of float32 elements per vertex. |
| layout*   Object.<string, AttributeLayout> | Map of attribute names to their layouts. |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md) | this |

## [setIndices(data)](#setindices-data)

Sets the index buffer of the geometry.

### Parameters

| data*   Uint16Array, Uint32Array | Index buffer. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md) | this |

## [getIndices()](#getindices)

Returns the index buffer, or null.

### Returns

| type | description |
| --- | --- |
| Uint16Array, Uint32Array, null |  |

## [setEdgeIndices(data)](#setedgeindices-data)

Sets edge wireframe indices. Every 2 consecutive values form a line segment.

### Parameters

| data*   Uint16Array, Uint32Array | Edge index buffer. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md) | this |

## [getEdgeIndices()](#getedgeindices)

Returns edge index buffer, or null.

### Returns

| type | description |
| --- | --- |
| Uint16Array, Uint32Array, null |  |

## [getEdgeCount()](#getedgecount)

Number of edge line segments (edgeIndices.length / 2).

### Returns

| type | description |
| --- | --- |
| number |  |

## [isCommitted()](#iscommitted)

Returns true after the geometry has been added to an InstanceCollection3D.

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [getByteSize()](#getbytesize)

Total byte size of all buffers.

### Returns

| type | description |
| --- | --- |
| number |  |

## [setBoundingBox(min, max)](#setboundingbox-min-max)

Explicitly sets the bounding box.

### Parameters

| min*   [Vector3](Math-Vector3.md) |  |
| --- | --- |
| max*   [Vector3](Math-Vector3.md) |  |

* Required

### Returns

| type | description |
| --- | --- |
| [BufferGeometry](Scene-BufferGeometry.md) | this |

## [getBoundingBox(target)](#getboundingbox-target)

Returns the bounding box. If target is provided, copies into it, otherwise returns a clone. Returns null if neither computed nor set.

### Parameters

| target   [Box3](Math-Box3.md) |  |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md), null |  |

## [isInterleaved()](#isinterleaved)

Returns true if the geometry uses an interleaved vertex buffer.

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [getPositionReader()](#getpositionreader)

Returns a function(vertexIndex, outVec3) that reads a decoded position into outVec3.

### Returns

| type | description |
| --- | --- |
| [VertexAttributeReader](globals-TypeDefs-VertexAttributeReader.md), null |  |

## [getNormalReader()](#getnormalreader)

Returns a function(vertexIndex, outVec3) that reads a decoded normal into outVec3.

### Returns

| type | description |
| --- | --- |
| [VertexAttributeReader](globals-TypeDefs-VertexAttributeReader.md), null |  |

## [getNormal(index, target)](#getnormal-index-target)

Decodes a normal from the vertex buffer. For performance critical readbacks of large parts of the geometry use getNormalReader instead.

### Parameters

| index*   number | The index of the vertex. |
| --- | --- |
| target*   [Vector3](Math-Vector3.md) | The target vector to store the decoded normal. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md), null | The decoded normal or null if the normal is not set. |

## [getPosition(index, target)](#getposition-index-target)

Decodes a position from the vertex buffer. For performance critical readbacks of large parts of the geometry use getPositionReader instead.

### Parameters

| index*   number | The index of the vertex. |
| --- | --- |
| target*   [Vector3](Math-Vector3.md) | The target vector to store the decoded position. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md), null | The decoded position or null if the position is not set. |
