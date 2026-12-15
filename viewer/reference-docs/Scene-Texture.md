# Texture

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/Texture/

---

Autodesk.Viewing.Scene

# Texture

## [new Texture(image, mapping, wrapS, wrapT, magFilter, minFilter, format, type, anisotropy)](#new-texture-image-mapping-wraps-wrapt-magfilter-minfilter-format-type-anisotropy)

Represents a texture: image data together with the sampling, wrapping and mapping parameters used when it is applied to a material.

The numeric `mapping`, `wrapS`/`wrapT`, `magFilter`/`minFilter`, `format` and `type` parameters take the corresponding texture constants.

### Parameters

| image   Object | Image data for the texture (e.g. an `HTMLImageElement`, `HTMLCanvasElement` or `HTMLVideoElement`). |
| --- | --- |
| mapping   Mapping | How the texture is mapped to the surface. Default: UV mapping. |
| wrapS   Wrapping | Horizontal (U) wrapping mode. Default: clamp to edge. |
| wrapT   Wrapping | Vertical (V) wrapping mode. Default: clamp to edge. |
| magFilter   Filter | Magnification filter. Default: linear. |
| minFilter   Filter | Minification filter. Default: linear mip-map linear. |
| format   TextureFormat | Pixel format. Default: RGBA. |
| type   TextureType | Pixel data type. Default: unsigned byte. |
| anisotropy   number | Number of samples taken along the axis of highest anisotropy. Default: `1`. |

# Methods

## [getName()](#getname)

### Returns

| type | description |
| --- | --- |
| string | Optional name of this texture. |

## [setName(name)](#setname-name)

### Parameters

| name*   string | Optional name of this texture. |
| --- | --- |

* Required

## [getImage()](#getimage)

### Returns

| type | description |
| --- | --- |
| Object | Image data for the texture. |

## [setImage(image)](#setimage-image)

### Parameters

| image*   Object | Image data for the texture. Flags the texture for re-upload. |
| --- | --- |

* Required

## [getWrapS()](#getwraps)

### Returns

| type | description |
| --- | --- |
| Wrapping | Horizontal (U) wrapping mode. |

## [setWrapS(wrapS)](#setwraps-wraps)

### Parameters

| wrapS*   Wrapping | Horizontal (U) wrapping mode. Flags the texture for re-upload. |
| --- | --- |

* Required

## [getWrapT()](#getwrapt)

### Returns

| type | description |
| --- | --- |
| Wrapping | Vertical (V) wrapping mode. |

## [setWrapT(wrapT)](#setwrapt-wrapt)

### Parameters

| wrapT*   Wrapping | Vertical (V) wrapping mode. Flags the texture for re-upload. |
| --- | --- |

* Required

## [getMagFilter()](#getmagfilter)

### Returns

| type | description |
| --- | --- |
| Filter | Magnification filter. |

## [setMagFilter(magFilter)](#setmagfilter-magfilter)

### Parameters

| magFilter*   Filter | Magnification filter. Flags the texture for re-upload. |
| --- | --- |

* Required

## [getMinFilter()](#getminfilter)

### Returns

| type | description |
| --- | --- |
| Filter | Minification filter. |

## [setMinFilter(minFilter)](#setminfilter-minfilter)

### Parameters

| minFilter*   Filter | Minification filter. Flags the texture for re-upload. |
| --- | --- |

* Required

## [getOffset()](#getoffset)

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | A defensive clone of how many times the texture is offset, in each direction. |

## [setOffset(offset)](#setoffset-offset)

### Parameters

| offset*   [Vector2](Math-Vector2.md) | How many times the texture is offset, in each direction. Copied into the existing Vector2. Flags the texture for re-upload. |
| --- | --- |

* Required

## [getRepeat()](#getrepeat)

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | A defensive clone of how many times the texture is repeated, in each direction. |

## [setRepeat(repeat)](#setrepeat-repeat)

### Parameters

| repeat*   [Vector2](Math-Vector2.md) | How many times the texture is repeated, in each direction. Copied into the existing Vector2. Flags the texture for re-upload. |
| --- | --- |

* Required

## [clone(texture)](#clone-texture)

Copies this texture’s properties into the given texture.

### Parameters

| texture   [Texture](Scene-Texture.md) | Texture to copy into. A new texture is created if omitted. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Texture](Scene-Texture.md) | The target texture. |

## [dispose()](#dispose)

Releases GPU resources held by this texture by dispatching a `dispose` event.
