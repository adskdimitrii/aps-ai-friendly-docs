# Color

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/Color/

---

Autodesk.Viewing.Scene

# Color

## [new Color(colorOrRed, green, blue)](#new-color-colororred-green-blue)

Represents an RGB color. Each component (`r`, `g`, `b`) is a number in the range `0.0` to `1.0`.

The color can be initialized from a hexadecimal value, a CSS-style string (`'rgb(255,0,0)'`, `'#ff0000'`, …), or another color. Passing three arguments is interpreted as separate red, green and blue components.

### Parameters

| colorOrRed   number, string, [Color](Scene-Color.md) | Hex, CSS string, or color to copy. Or pass `(r, g, b)` in `0.0..1.0`. |
| --- | --- |
| green   number | Green component in `0.0..1.0`. |
| blue   number | Blue component in `0.0..1.0`. |

# Properties

| r   number | The red component, in the range `0.0` to `1.0`. Default: `1`. |
| --- | --- |
| g   number | The green component, in the range `0.0` to `1.0`. Default: `1`. |
| b   number | The blue component, in the range `0.0` to `1.0`. Default: `1`. |

# Methods

## [set(value)](#set-value)

Sets this color from a hex value, a CSS color string, or another color.

### Parameters

| value*   number, string, [Color](Scene-Color.md) | Hex value, CSS color string, or color to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [setHex(hex)](#sethex-hex)

Sets this color from a hexadecimal value (e.g. `0xff0000`).

### Parameters

| hex*   number | Hexadecimal color value. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [setRGB(r, g, b)](#setrgb-r-g-b)

Sets the red, green and blue components.

### Parameters

| r*   number | Red component, in the range `0.0` to `1.0`. |
| --- | --- |
| g*   number | Green component, in the range `0.0` to `1.0`. |
| b*   number | Blue component, in the range `0.0` to `1.0`. |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [setHSL(h, s, l)](#sethsl-h-s-l)

Sets this color from hue, saturation and lightness components.

### Parameters

| h*   number | Hue, in the range `0.0` to `1.0`. |
| --- | --- |
| s*   number | Saturation, in the range `0.0` to `1.0`. |
| l*   number | Lightness, in the range `0.0` to `1.0`. |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [setStyle(style)](#setstyle-style)

Sets this color from a CSS-style string, e.g. `'rgb(255,0,0)'`, `'rgb(100%,0%,0%)'`, `'#ff0000'`, or `'#f00'`.

### Parameters

| style*   string | CSS color string. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [copy(color)](#copy-color)

Copies the components of the given color into this color.

### Parameters

| color*   [Color](Scene-Color.md) | Color to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [copyGammaToLinear(color, gammaFactor)](#copygammatolinear-color-gammafactor)

Copies the given color, converting it from gamma to linear color space.

### Parameters

| color*   [Color](Scene-Color.md) | Color to copy. |
| --- | --- |
| gammaFactor   number | Gamma factor. |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [copyLinearToGamma(color, gammaFactor)](#copylineartogamma-color-gammafactor)

Copies the given color, converting it from linear to gamma color space.

### Parameters

| color*   [Color](Scene-Color.md) | Color to copy. |
| --- | --- |
| gammaFactor   number | Gamma factor. |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [convertGammaToLinear()](#convertgammatolinear)

Converts this color from gamma to linear color space in place.

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [convertLinearToGamma()](#convertlineartogamma)

Converts this color from linear to gamma color space in place.

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [getHex()](#gethex)

Returns the hexadecimal value of this color.

### Returns

| type | description |
| --- | --- |
| number | Hexadecimal color value. |

## [getHexString()](#gethexstring)

Returns the hexadecimal value of this color as a 6-digit string (e.g. `'ff0000'`).

### Returns

| type | description |
| --- | --- |
| string | Hexadecimal color string. |

## [getHSL(optionalTarget)](#gethsl-optionaltarget)

Returns the hue, saturation and lightness of this color.

### Parameters

| optionalTarget   Object | Optional object to write the result into. A new object is created if omitted. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| Object | The hue, saturation and lightness, each in the range `0.0` to `1.0`. |

## [getStyle()](#getstyle)

Returns this color as a CSS `rgb(...)` string.

### Returns

| type | description |
| --- | --- |
| string | CSS color string, e.g. `'rgb(255,0,0)'`. |

## [offsetHSL(h, s, l)](#offsethsl-h-s-l)

Offsets this color’s hue, saturation and lightness by the given amounts.

### Parameters

| h*   number | Hue offset. |
| --- | --- |
| s*   number | Saturation offset. |
| l*   number | Lightness offset. |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [add(color)](#add-color)

Adds the given color’s components to this color.

### Parameters

| color*   [Color](Scene-Color.md) | Color to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [addColors(color1, color2)](#addcolors-color1-color2)

Sets this color to the component-wise sum of two colors.

### Parameters

| color1*   [Color](Scene-Color.md) | First color. |
| --- | --- |
| color2*   [Color](Scene-Color.md) | Second color. |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [addScalar(s)](#addscalar-s)

Adds a scalar value to each component of this color.

### Parameters

| s*   number | Scalar value to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [multiply(color)](#multiply-color)

Multiplies this color’s components by the given color’s components.

### Parameters

| color*   [Color](Scene-Color.md) | Color to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [multiplyScalar(s)](#multiplyscalar-s)

Multiplies each component of this color by a scalar value.

### Parameters

| s*   number | Scalar value to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [lerp(color, alpha)](#lerp-color-alpha)

Linearly interpolates this color toward the given color.

### Parameters

| color*   [Color](Scene-Color.md) | Color to interpolate toward. |
| --- | --- |
| alpha*   number | Interpolation factor, in the range `0.0` to `1.0`. |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [equals(c)](#equals-c)

Returns whether the given color equals this color.

### Parameters

| c*   [Color](Scene-Color.md) | Color to compare against. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | `true` if all components are equal. |

## [fromArray(array)](#fromarray-array)

Sets this color’s components from the first three elements of an array.

### Parameters

| array*   Array.<number> | Array of `[r, g, b]` values, each in the range `0.0` to `1.0`. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | This color. |

## [toArray(array, offset)](#toarray-array-offset)

Writes this color’s components into an array as `[r, g, b]`.

### Parameters

| array   Array.<number> | Array to write into. A new array is created if omitted. |
| --- | --- |
| offset   number | Offset into the array. |

### Returns

| type | description |
| --- | --- |
| Array.<number> | The array. |

## [clone()](#clone)

Returns a new color with the same components as this color.

### Returns

| type | description |
| --- | --- |
| [Color](Scene-Color.md) | A new color. |
