# Vector4

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Vector4/

---

Autodesk.Viewing.Math

# Vector4

## [new Vector4(x, y, z, w)](#new-vector4-x-y-z-w)

Represents a 4D vector.

### Parameters

| x   number | The x component. |
| --- | --- |
| y   number | The y component. |
| z   number | The z component. |
| w   number | The w component. |

# Properties

| x   number | The x component. |
| --- | --- |
| y   number | The y component. |
| z   number | The z component. |
| w   number | The w component. |

# Methods

## [set(x, y, z, w)](#set-x-y-z-w)

Set the components of this vector.

### Parameters

| x*   number | The x component. |
| --- | --- |
| y*   number | The y component. |
| z*   number | The z component. |
| w*   number | The w component. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setX(x)](#setx-x)

Set the x component.

### Parameters

| x*   number | The x component. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setY(y)](#sety-y)

Set the y component.

### Parameters

| y*   number | The y component. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setZ(z)](#setz-z)

Set the z component.

### Parameters

| z*   number | The z component. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setW(w)](#setw-w)

Set the w component.

### Parameters

| w*   number | The w component. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setComponent(index, value)](#setcomponent-index-value)

Set a component by index.

### Parameters

| index*   number | The component index (0=x, 1=y, 2=z, 3=w). |
| --- | --- |
| value*   number | The component value. |

* Required

## [getComponent(index)](#getcomponent-index)

Get a component by index.

### Parameters

| index*   number | The component index (0=x, 1=y, 2=z, 3=w). |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The component value. |

## [copy(v)](#copy-v)

Copy the components from another vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The vector to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [add(v)](#add-v)

Add a vector to this vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The vector to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [addScalar(s)](#addscalar-s)

Add a scalar to each component of this vector.

### Parameters

| s*   number | The scalar to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [addVectors(a, b)](#addvectors-a-b)

Set this vector to the sum of two vectors.

### Parameters

| a*   [Vector4](Math-Vector4.md) | The first vector. |
| --- | --- |
| b*   [Vector4](Math-Vector4.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [sub(v)](#sub-v)

Subtract a vector from this vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The vector to subtract. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [subScalar(s)](#subscalar-s)

Subtract a scalar from each component of this vector.

### Parameters

| s*   number | The scalar to subtract. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [subVectors(a, b)](#subvectors-a-b)

Set this vector to the difference of two vectors.

### Parameters

| a*   [Vector4](Math-Vector4.md) | The first vector. |
| --- | --- |
| b*   [Vector4](Math-Vector4.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [multiplyScalar(scalar)](#multiplyscalar-scalar)

Multiply this vector by a scalar.

### Parameters

| scalar*   number | The scalar to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [applyMatrix4(m)](#applymatrix4-m)

Apply a 4x4 matrix transformation to this vector.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The matrix to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [divideScalar(scalar)](#dividescalar-scalar)

Divide this vector by a scalar.

### Parameters

| scalar*   number | The scalar to divide by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setAxisAngleFromQuaternion(q)](#setaxisanglefromquaternion-q)

Set this vector to represent an axis-angle rotation from a quaternion.

### Parameters

| q*   [Quaternion](Math-Quaternion.md) | The quaternion (assumed to be normalized). |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setAxisAngleFromRotationMatrix(m)](#setaxisanglefromrotationmatrix-m)

Set this vector to represent an axis-angle rotation from a rotation matrix.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The rotation matrix (upper 3x3 assumed to be a pure rotation matrix). |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [min(v)](#min-v)

Set each component to the minimum of this vector and another vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The vector to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [max(v)](#max-v)

Set each component to the maximum of this vector and another vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The vector to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [clamp(min, max)](#clamp-min-max)

Clamp each component of this vector between corresponding components of min and max vectors.

### Parameters

| min*   [Vector4](Math-Vector4.md) | The minimum values. |
| --- | --- |
| max*   [Vector4](Math-Vector4.md) | The maximum values. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [clampScalar(minVal, maxVal)](#clampscalar-minval-maxval)

Clamp each component of this vector between scalar min and max values.

### Parameters

| minVal*   number | The minimum value. |
| --- | --- |
| maxVal*   number | The maximum value. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [floor()](#floor)

Apply floor to each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [ceil()](#ceil)

Apply ceil to each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [round()](#round)

Apply round to each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [roundToZero()](#roundtozero)

Round each component toward zero (floor for positive, ceil for negative).

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [negate()](#negate)

Negate each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [dot(v)](#dot-v)

Calculate the dot product of this vector and another vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The dot product. |

## [lengthSq()](#lengthsq)

Calculate the squared length of this vector.

### Returns

| type | description |
| --- | --- |
| number | The squared length. |

## [length()](#length)

Calculate the length of this vector.

### Returns

| type | description |
| --- | --- |
| number | The length. |

## [lengthManhattan()](#lengthmanhattan)

Calculate the Manhattan length (sum of absolute values) of this vector.

### Returns

| type | description |
| --- | --- |
| number | The Manhattan length. |

## [normalize()](#normalize)

Normalize this vector to unit length.

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [setLength(l)](#setlength-l)

Set the length of this vector. Zero-length vectors are left unchanged.

### Parameters

| l*   number | The desired length. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [lerp(v, alpha)](#lerp-v-alpha)

Set this vector to the linear interpolation between this vector and another vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The target vector. |
| --- | --- |
| alpha*   number | The interpolation factor (0-1). |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [lerpVectors(v1, v2, alpha)](#lerpvectors-v1-v2-alpha)

Set this vector to the linear interpolation between two vectors.

### Parameters

| v1*   [Vector4](Math-Vector4.md) | The start vector. |
| --- | --- |
| v2*   [Vector4](Math-Vector4.md) | The end vector. |
| alpha*   number | The interpolation factor (0-1). |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [equals(v)](#equals-v)

Check if this vector equals another vector.

### Parameters

| v*   [Vector4](Math-Vector4.md) | The vector to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if all components are equal. |

## [fromArray(array, offset)](#fromarray-array-offset)

Set this vector from an array.

### Parameters

| array*   Array.<number> | The source array. |
| --- | --- |
| offset   number | The offset into the array. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A reference to this vector. |

## [toArray(array, offset)](#toarray-array-offset)

Convert this vector to an array.

### Parameters

| array   Array.<number> | The target array. |
| --- | --- |
| offset   number | The offset into the array. |

### Returns

| type | description |
| --- | --- |
| Array.<number> | The array containing the vector components. |

## [clone()](#clone)

Create a clone of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector4](Math-Vector4.md) | A new vector with the same components. |
