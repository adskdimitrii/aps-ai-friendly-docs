# StandardMaterial

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/StandardMaterial/

---

Autodesk.Viewing.Scene

# StandardMaterial

Lit surface material for opaque and transparent 3D geometry.

Uses an energy-conserving Blinn-Phong + Schlick-Fresnel BRDF for direct lights, a Lagarde-style PMREM for image-based reflection, and Ashikhmin-Shirley diffuse attenuation to couple diffuse and specular energy at grazing angles.

## [new StandardMaterial(params)](#new-standardmaterial-params)

### Parameters

Expand all

| params   object |  |
| --- | --- |
| color   [Color](Scene-Color.md) | Diffuse albedo. Default: white. |
| opacity   number | Surface opacity in `[0, 1]`. Default: `1`. |
| specularColor   [Color](Scene-Color.md) | Specular tint / F0 (see class description). Default: dark grey. |
| specularPower   number | Blinn-Phong exponent and PMREM mip selector (see class description). Default: `30`. |
| fresnelStrength   number | Fresnel intensity scalar. `0.0` bypasses Fresnel entirely. Default: `1`. |
| metal   boolean | Metal shading branch. Default: `false`. |
| map   [Texture](Scene-Texture.md) | Diffuse (albedo) texture. |
| specularMap   [Texture](Scene-Texture.md) | Specular texture. |
| normalMap   [Texture](Scene-Texture.md) | Tangent-space normal map. Mutually exclusive with `bumpMap`. |
| normalScale   [Vector2](Math-Vector2.md) | Normal-map intensity. Default: `(1, 1)`. |
| bumpMap   [Texture](Scene-Texture.md) | Height-based bump map. Mutually exclusive with `normalMap`. |
| bumpScale   number | Bump-map intensity. Default: `1`. |
| alphaMap   [Texture](Scene-Texture.md) | Alpha mask texture. |
| vertexColors   boolean | Multiply surface color by per-vertex colors. Default: `false`. |
| side   Side | Faces to render. Default: `Side.Front`. |
| depthWrite   boolean | Write to the depth buffer. Default: `true`. |
| depthTest   boolean | Depth-test against the depth buffer. Default: `true`. |
| transparent   boolean | Render in the transparent pass with alpha blending. Default: `false`. |

# Methods

## [clone(material)](#clone-material)

### Parameters

| material   [StandardMaterial](Scene-StandardMaterial.md) | Target to copy into. Default: a new StandardMaterial. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [StandardMaterial](Scene-StandardMaterial.md) |  |

## [getColor()](#getcolor)

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | A defensive clone of the diffuse albedo color. |

## [setColor(c)](#setcolor-c)

### Parameters

| c*   [Color](Scene-Color.md) | Diffuse albedo. Copied into the existing Color. |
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

## [getSpecularColor()](#getspecularcolor)

Returns the specular color.

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | A defensive clone of the specular color. |

## [setSpecularColor(c)](#setspecularcolor-c)

Sets the specular color. Drives the direct-light specular tint, the Schlick F0 in the IBL term, and the reflection tint when `metal = true`.

### Parameters

| c*   [Color](Scene-Color.md) | Specular tint / F0 color. Copied into the existing Color. |
| --- | --- |

* Required

## [getSpecularPower()](#getspecularpower)

Returns the Blinn-Phong specular exponent.

### Returns

| type | description |
| --- | --- |
| number |  |

## [setSpecularPower(s)](#setspecularpower-s)

Sets the Blinn-Phong specular exponent. Drives both the direct-light highlight sharpness and the PMREM mip selector for IBL reflections — a single value controls both. Not in `[0, 1]`; typical range `[1, 2048]`. Not equivalent to a roughness or glossiness factor.

### Parameters

| s*   number | Blinn-Phong exponent. Typical range `[1, 2048]`. |
| --- | --- |

* Required

## [getFresnelStrength()](#getfresnelstrength)

Returns the Fresnel intensity scalar.

### Returns

| type | description |
| --- | --- |
| number |  |

## [setFresnelStrength(r)](#setfresnelstrength-r)

Sets the Fresnel intensity scalar. Scales the alpha-Fresnel applied to transparent materials and the clearcoat Fresnel strength. Setting exactly `0.0` bypasses Fresnel entirely. **Not a BRDF F0** — F0 is `specularColor`.

### Parameters

| r*   number | Fresnel intensity. `0.0` disables Fresnel. |
| --- | --- |

* Required

## [getNormalScale()](#getnormalscale)

Returns the normal-map intensity scale.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | A defensive clone of the normal-map intensity scale. |

## [setNormalScale(v)](#setnormalscale-v)

Sets the normal-map intensity scale. Note: `normalScale.x` damps Fresnel as a side-effect — high values implicitly read as “rougher” surfaces, reducing reflection sharpness.

### Parameters

| v*   [Vector2](Math-Vector2.md) | Normal-map intensity. Copied into the existing Vector2. |
| --- | --- |

* Required

## [getBumpScale()](#getbumpscale)

Returns the bump-map intensity scale.

### Returns

| type | description |
| --- | --- |
| number | Bump-map intensity scale. |

## [setBumpScale(s)](#setbumpscale-s)

Sets the bump-map intensity scale. Note: high values damp Fresnel as a side-effect — bumpy surfaces implicitly read as rougher, reducing reflection sharpness.

### Parameters

| s*   number | Bump-map intensity. |
| --- | --- |

* Required

## [getMap()](#getmap)

Returns the diffuse (albedo) texture.

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | Diffuse (albedo) texture, or `null`. |

## [setMap(t)](#setmap-t)

Sets the diffuse (albedo) texture.

### Parameters

| t*   [Texture](Scene-Texture.md) | Diffuse (albedo) texture, or `null`. |
| --- | --- |

* Required

## [getSpecularMap()](#getspecularmap)

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | Specular texture, or `null`. |

## [setSpecularMap(t)](#setspecularmap-t)

Sets the specular texture.

### Parameters

| t*   [Texture](Scene-Texture.md) | Specular texture, or `null`. |
| --- | --- |

* Required

## [getNormalMap()](#getnormalmap)

Note: `bumpMap` and `normalMap` share a single texture slot in WebGPU — only one can be active at a time.

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | Tangent-space normal map, or `null`. |

## [setNormalMap(t)](#setnormalmap-t)

Sets the tangent-space normal map. Note: setting both `normalMap` and `bumpMap` are mutually exclusive.

### Parameters

| t*   [Texture](Scene-Texture.md) | Normal map, or `null`. |
| --- | --- |

* Required

## [getBumpMap()](#getbumpmap)

Gets the height-based bump map.

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | Height-based bump map, or `null`. |

## [setBumpMap(t)](#setbumpmap-t)

Sets the height-based bump map. Note: setting both `bumpMap` and `normalMap` are mutually exclusive.

### Parameters

| t*   [Texture](Scene-Texture.md) | Bump map, or `null`. |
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

## [getMetal()](#getmetal)

Whether the metal shading branch is active. When `true`, the shader skips Fresnel in the IBL term and tints the reflection by `specularColor`.

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [setMetal(v)](#setmetal-v)

### Parameters

| v*   boolean | Metal shading flag. Avoid toggling at runtime in WebGPU. |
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
