# UnlitMaterial

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/UnlitMaterial/

---

Autodesk.Viewing.Scene

# UnlitMaterial

A simple, unlit material for 3D surfaces.

## [new UnlitMaterial(params)](#new-unlitmaterial-params)

### Parameters

Expand all

| params   object |  |
| --- | --- |
| color   [Color](Scene-Color.md) | Diffuse surface color. Default: white. |
| opacity   number | Surface opacity in `[0, 1]`. Default: `1`. |
| map   [Texture](Scene-Texture.md) | Color (albedo) texture. |
| alphaMap   [Texture](Scene-Texture.md) | Alpha mask texture. |
| vertexColors   boolean | Multiply surface color by per-vertex colors. Default: `false`. |
| side   Side | Faces to render. Default: `Side.Front`. |
| depthWrite   boolean | Write to the depth buffer. Default: `true`. |
| depthTest   boolean | Depth-test against the depth buffer. Default: `true`. |
| transparent   boolean | Render in the transparent pass with alpha blending. Default: `false`. |

# Methods

## [clone(material)](#clone-material)

### Parameters

| material   [UnlitMaterial](Scene-UnlitMaterial.md) | Target to copy into. Default: a new UnlitMaterial. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [UnlitMaterial](Scene-UnlitMaterial.md) |  |

## [getColor()](#getcolor)

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | A defensive clone of the diffuse color. |

## [setColor(c)](#setcolor-c)

### Parameters

| c*   [Color](Scene-Color.md) | Diffuse color. Copied into the existing Color. |
| --- | --- |

* Required

## [getOpacity()](#getopacity)

### Returns

| type | description |
| --- | --- |
| number | Surface opacity in `[0, 1]`. |

## [setOpacity(o)](#setopacity-o)

### Parameters

| o*   number | Surface opacity in `[0, 1]`. Requires `setTransparent(true)` for `< 1`. |
| --- | --- |

* Required

## [getMap()](#getmap)

Returns the color (albedo) texture.

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | Color (albedo) texture, or `null`. |

## [setMap(t)](#setmap-t)

Sets the color (albedo) texture.

### Parameters

| t*   [Texture](Scene-Texture.md) | Color (albedo) texture, or `null`. |
| --- | --- |

* Required

## [getAlphaMap()](#getalphamap)

Gets the alpha mask texture.

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | Alpha mask texture, or `null`. |

## [setAlphaMap(t)](#setalphamap-t)

Sets the alpha mask texture.

### Parameters

| t*   [Texture](Scene-Texture.md) | Alpha mask texture, or `null`. |
| --- | --- |

* Required

## [getVertexColors()](#getvertexcolors)

### Returns

| type | description |
| --- | --- |
| boolean | Whether to multiply the surface color by per-vertex colors. |

## [setVertexColors(v)](#setvertexcolors-v)

### Parameters

| v*   boolean | Whether to multiply the surface color by per-vertex colors. |
| --- | --- |

* Required

## [getSide()](#getside)

Gets which face(s) of a polygon are rendered.

### Returns

| type | description |
| --- | --- |
| Side | Faces to render. |

## [setSide(s)](#setside-s)

Sets which face(s) of a polygon are rendered.

### Parameters

| s*   Side | Faces to render. |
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
