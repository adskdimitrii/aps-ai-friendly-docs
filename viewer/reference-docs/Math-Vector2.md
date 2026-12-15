# Vector2

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Vector2/

---

Autodesk.Viewing.Math

# Vector2

## [new Vector2(x, y)](#new-vector2-x-y)

Represents a 2D vector.

### Parameters

| x   number | The x component. |
| --- | --- |
| y   number | The y component. |

# Properties

| x   number | The x component. |
| --- | --- |
| y   number | The y component. |

# Methods

## [set(x, y)](#set-x-y)

Sets the x and y components.

### Parameters

| x*   number | The x component. |
| --- | --- |
| y*   number | The y component. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [setX(x)](#setx-x)

Sets the x component.

### Parameters

| x*   number | The x value. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [setY(y)](#sety-y)

Sets the y component.

### Parameters

| y*   number | The y value. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [setComponent(index, value)](#setcomponent-index-value)

Sets a component by index (0 = x, 1 = y).

### Parameters

| index*   number | The component index. |
| --- | --- |
| value*   number | The value to set. |

* Required

### Returns

| type | description |
| --- | --- |
| void |  |

## [getComponent(index)](#getcomponent-index)

Gets a component by index (0 = x, 1 = y).

### Parameters

| index*   number | The component index. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The component value. |

## [copy(v)](#copy-v)

Copies the x and y components from the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [add(v)](#add-v)

Adds the given vector to this vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [addScalar(s)](#addscalar-s)

Adds a scalar value to both components.

### Parameters

| s*   number | The scalar to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [addVectors(a, b)](#addvectors-a-b)

Sets this vector to the sum of two vectors.

### Parameters

| a*   [Vector2](Math-Vector2.md) | The first vector. |
| --- | --- |
| b*   [Vector2](Math-Vector2.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [sub(v)](#sub-v)

Subtracts the given vector from this vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to subtract. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [subScalar(s)](#subscalar-s)

Subtracts a scalar value from both components.

### Parameters

| s*   number | The scalar to subtract. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [subVectors(a, b)](#subvectors-a-b)

Sets this vector to the difference of two vectors (a - b).

### Parameters

| a*   [Vector2](Math-Vector2.md) | The first vector. |
| --- | --- |
| b*   [Vector2](Math-Vector2.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [multiply(v)](#multiply-v)

Multiplies this vector component-wise by the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [multiplyScalar(s)](#multiplyscalar-s)

Multiplies both components by a scalar.

### Parameters

| s*   number | The scalar to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [divide(v)](#divide-v)

Divides this vector component-wise by the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to divide by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [divideScalar(scalar)](#dividescalar-scalar)

Divides both components by a scalar. If scalar is 0, components are set to 0.

### Parameters

| scalar*   number | The scalar to divide by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [min(v)](#min-v)

Sets each component to the minimum of this vector and the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to compare against. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [max(v)](#max-v)

Sets each component to the maximum of this vector and the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to compare against. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [clamp(min, max)](#clamp-min-max)

Clamps each component between the corresponding components of min and max.

### Parameters

| min*   [Vector2](Math-Vector2.md) | The minimum bounds. |
| --- | --- |
| max*   [Vector2](Math-Vector2.md) | The maximum bounds. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [clampScalar(minVal, maxVal)](#clampscalar-minval-maxval)

Clamps each component between the given scalar min and max values.

### Parameters

| minVal*   number | The minimum value. |
| --- | --- |
| maxVal*   number | The maximum value. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [floor()](#floor)

Floors each component.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [ceil()](#ceil)

Ceils each component.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [round()](#round)

Rounds each component to the nearest integer.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [roundToZero()](#roundtozero)

Rounds each component toward zero.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [negate()](#negate)

Negates each component.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [dot(v)](#dot-v)

Computes the dot product of this vector and the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The dot product. |

## [lengthSq()](#lengthsq)

Returns the squared length of this vector.

### Returns

| type | description |
| --- | --- |
| number | The squared length. |

## [length()](#length)

Returns the length (magnitude) of this vector.

### Returns

| type | description |
| --- | --- |
| number | The length (magnitude) of this vector. |

## [normalize()](#normalize)

Normalizes this vector to unit length.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [distanceTo(v)](#distanceto-v)

Returns the distance from this vector to the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The distance. |

## [distanceToSquared(v)](#distancetosquared-v)

Returns the squared distance from this vector to the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The squared distance. |

## [setLength(l)](#setlength-l)

Scales this vector so that its length equals the given value.

### Parameters

| l*   number | The desired length. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [lerp(v, alpha)](#lerp-v-alpha)

Linearly interpolates between this vector and the given vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The target vector. |
| --- | --- |
| alpha*   number | The interpolation factor (0–1). |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [lerpVectors(v1, v2, alpha)](#lerpvectors-v1-v2-alpha)

Sets this vector to the linear interpolation between v1 and v2.

### Parameters

| v1*   [Vector2](Math-Vector2.md) | The start vector. |
| --- | --- |
| v2*   [Vector2](Math-Vector2.md) | The end vector. |
| alpha*   number | The interpolation factor (0–1). |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [equals(v)](#equals-v)

Returns true if the given vector has the same x and y as this vector.

### Parameters

| v*   [Vector2](Math-Vector2.md) | The vector to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [fromArray(array, offset)](#fromarray-array-offset)

Sets this vector’s components from an array.

### Parameters

| array*   Array.<number> | The source array. |
| --- | --- |
| offset   number | Index to start reading from. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | This vector. |

## [toArray(array, offset)](#toarray-array-offset)

Writes this vector’s components into an array.

### Parameters

| array   Array.<number> | The target array. |
| --- | --- |
| offset   number | Index to start writing at. |

### Returns

| type | description |
| --- | --- |
| Array.<number> | The array. |

## [clone()](#clone)

Returns a new Vector2 with the same x and y as this vector.

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | A new clone. |
