# PointsMaterial

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/PointsMaterial/

---

Autodesk.Viewing.Scene

# PointsMaterial

Unlit material for 3D point geometry.

## [new PointsMaterial(params)](#new-pointsmaterial-params)

### Parameters

Expand all

| params   object |  |
| --- | --- |
| color   [Color](Scene-Color.md) | Point color. Default: white. |
| opacity   number | Point opacity in `[0, 1]`. Default: `1`. |
| size   number | Point size in pixels. Default: `1`. |
| map   [Texture](Scene-Texture.md) | Texture map applied to each point sprite. Default: `null`. |
| vertexColors   boolean | Use per-vertex colors stored in the geometry. Default: `false`. |
| depthWrite   boolean | Write to the depth buffer. Default: `true`. |
| depthTest   boolean | Depth-test against the depth buffer. Default: `true`. |
| transparent   boolean | Render in the transparent pass with alpha blending. Default: `false`. |

# Methods

## [clone(material)](#clone-material)

### Parameters

| material   [PointsMaterial](Scene-PointsMaterial.md) | Target to copy into. Default: a new PointsMaterial. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [PointsMaterial](Scene-PointsMaterial.md) |  |

## [getColor()](#getcolor)

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | A copy of the point color. |

## [setColor(c)](#setcolor-c)

### Parameters

| c*   [Color](Scene-Color.md) | Point color. Copied into the existing Color. |
| --- | --- |

* Required

## [getOpacity()](#getopacity)

### Returns

| type | description |
| --- | --- |
| number | Point opacity in `[0, 1]`. |

## [setOpacity(o)](#setopacity-o)

### Parameters

| o*   number | Point opacity in `[0, 1]`. Requires `setTransparent(true)` for `< 1`. |
| --- | --- |

* Required

## [getSize()](#getsize)

### Returns

| type | description |
| --- | --- |
| number | Point size in pixels. |

## [setSize(s)](#setsize-s)

### Parameters

| s*   number | Point size in pixels. |
| --- | --- |

* Required

## [getMap()](#getmap)

Returns the texture map applied to each point sprite.

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | Texture map, or `null`. |

## [setMap(t)](#setmap-t)

Sets the texture map applied to each point sprite.

### Parameters

| t*   [Texture](Scene-Texture.md) | Texture map, or `null`. |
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
