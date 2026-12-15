# LineMaterial

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/LineMaterial/

---

Autodesk.Viewing.Scene

# LineMaterial

Unlit material for 3D line geometry.

Use with geometry whose index buffer contains consecutive vertex-index pairs (each pair defines one line segment). Lines are always 1 px wide.

## [new LineMaterial(params)](#new-linematerial-params)

### Parameters

Expand all

| params   object |  |
| --- | --- |
| color   [Color](Scene-Color.md) | Line color. Default: white. |
| opacity   number | Line opacity in `[0, 1]`. Default: `1`. |
| vertexColors   boolean | Use per-vertex colors stored in the geometry. Default: `false`. |
| depthWrite   boolean | Write to the depth buffer. Default: `true`. |
| depthTest   boolean | Depth-test against the depth buffer. Default: `true`. |
| transparent   boolean | Render in the transparent pass with alpha blending. Default: `false`. |

# Methods

## [clone(material)](#clone-material)

### Parameters

| material   [LineMaterial](Scene-LineMaterial.md) | Target to copy into. Default: a new LineMaterial. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [LineMaterial](Scene-LineMaterial.md) |  |

## [getColor()](#getcolor)

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | A copy of the line color. |

## [setColor(c)](#setcolor-c)

### Parameters

| c*   [Color](Scene-Color.md) | Line color. Copied into the existing Color. |
| --- | --- |

* Required

## [getOpacity()](#getopacity)

### Returns

| type | description |
| --- | --- |
| number | Line opacity in `[0, 1]`. |

## [setOpacity(o)](#setopacity-o)

### Parameters

| o*   number | Line opacity in `[0, 1]`. Requires `setTransparent(true)` for `< 1`. |
| --- | --- |

* Required

## [getVertexColors()](#getvertexcolors)

### Returns

| type | description |
| --- | --- |
| boolean | Whether to use per-vertex colors from the geometry’s `color` attribute. |

## [setVertexColors(v)](#setvertexcolors-v)

### Parameters

| v*   boolean | Whether to use per-vertex colors. |
| --- | --- |

* Required

## [getDepthWrite()](#getdepthwrite)

### Returns

| type | description |
| --- | --- |
| boolean | Whether to write to the depth buffer. |

## [setDepthWrite(v)](#setdepthwrite-v)

### Parameters

| v*   boolean | Whether to write to the depth buffer. |
| --- | --- |

* Required

## [getDepthTest()](#getdepthtest)

### Returns

| type | description |
| --- | --- |
| boolean | Whether to depth-test against the depth buffer. |

## [setDepthTest(v)](#setdepthtest-v)

### Parameters

| v*   boolean | Whether to depth-test against the depth buffer. |
| --- | --- |

* Required

## [getTransparent()](#gettransparent)

### Returns

| type | description |
| --- | --- |
| boolean | Whether the material renders in the transparent pass. |

## [setTransparent(v)](#settransparent-v)

### Parameters

| v*   boolean | Whether the material renders in the transparent pass with alpha blending. |
| --- | --- |

* Required
