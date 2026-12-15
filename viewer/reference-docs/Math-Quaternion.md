# Quaternion

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Quaternion/

---

Autodesk.Viewing.Math

# Quaternion

## [new Quaternion(x, y, z, w)](#new-quaternion-x-y-z-w)

Quaternion representation of a rotation.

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

Set the components of this quaternion.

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
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [copy(quaternion)](#copy-quaternion)

Copy the components from another quaternion.

### Parameters

| quaternion*   [Quaternion](Math-Quaternion.md) | The quaternion to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [setFromAxisAngle(axis, angle)](#setfromaxisangle-axis-angle)

Set this quaternion from an axis and angle.

### Parameters

| axis*   [Vector3](Math-Vector3.md) | The axis (assumed to be normalized). |
| --- | --- |
| angle*   number | The angle in radians. |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [setFromRotationMatrix(m)](#setfromrotationmatrix-m)

Set this quaternion from a rotation matrix.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | A 4x4 matrix with a pure rotation in the upper 3x3. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [setFromUnitVectors(vFrom, vTo)](#setfromunitvectors-vfrom-vto)

Set this quaternion from two unit vectors.

### Parameters

| vFrom*   [Vector3](Math-Vector3.md) | The from vector (assumed to be normalized). |
| --- | --- |
| vTo*   [Vector3](Math-Vector3.md) | The to vector (assumed to be normalized). |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [invert()](#invert)

Invert this quaternion.

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [conjugate()](#conjugate)

Calculate the conjugate of this quaternion. For a normalized quaternion this is also its inverse.

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [dot(v)](#dot-v)

Calculate the dot product of this quaternion and another.

### Parameters

| v*   [Quaternion](Math-Quaternion.md) | The other quaternion. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The dot product. |

## [lengthSq()](#lengthsq)

Calculate the squared length of this quaternion.

### Returns

| type | description |
| --- | --- |
| number | The squared length. |

## [length()](#length)

Calculate the length of this quaternion.

### Returns

| type | description |
| --- | --- |
| number | The length. |

## [normalize()](#normalize)

Normalize this quaternion.

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [multiply(q)](#multiply-q)

Multiply this quaternion by another quaternion.

### Parameters

| q*   [Quaternion](Math-Quaternion.md) | The quaternion to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [multiplyQuaternions(a, b)](#multiplyquaternions-a-b)

Set this quaternion to the product of two quaternions.

### Parameters

| a*   [Quaternion](Math-Quaternion.md) | The first quaternion. |
| --- | --- |
| b*   [Quaternion](Math-Quaternion.md) | The second quaternion. |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [slerp(qb, t)](#slerp-qb-t)

Spherical linear interpolation between this quaternion and another.

### Parameters

| qb*   [Quaternion](Math-Quaternion.md) | The other quaternion. |
| --- | --- |
| t*   number | The interpolation factor between 0 and 1. |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [slerpQuaternions(qa, qb, t)](#slerpquaternions-qa-qb-t)

Linear spherical interpolation between the given quaternions. The result is stored in this quaternion.

### Parameters

| qa*   [Quaternion](Math-Quaternion.md) | The initial quaternion. |
| --- | --- |
| qb*   [Quaternion](Math-Quaternion.md) | The final quaternion. |
| t*   number | The interpolation factor in the interval [0, 1]. |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | This quaternion. |

## [equals(quaternion)](#equals-quaternion)

Check if this quaternion equals another quaternion.

### Parameters

| quaternion*   [Quaternion](Math-Quaternion.md) | The quaternion to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the quaternions are equal. |

## [fromArray(array, offset)](#fromarray-array-offset)

Set this quaternion from an array.

### Parameters

| array*   Array.<number> | The source array. |
| --- | --- |
| offset   number | The offset into the array. |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [toArray(array, offset)](#toarray-array-offset)

Convert this quaternion to an array.

### Parameters

| array   Array.<number> | The target array. |
| --- | --- |
| offset   number | The offset into the array. |

### Returns

| type | description |
| --- | --- |
| Array.<number> | The array [x, y, z, w]. |

## [onChange(callback)](#onchange-callback)

Set the callback function to be called when this quaternion changes.

### Parameters

| callback*   function | The callback function. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A reference to this quaternion. |

## [clone()](#clone)

Create a clone of this quaternion.

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | A new quaternion with the same components. |

## [slerp(qa, qb, qm, t)](#slerp-qa-qb-qm-t)

Static method for linear spherical interpolation between the given quaternions. The result is stored in qm.

### Parameters

| qa*   [Quaternion](Math-Quaternion.md) | The initial quaternion. |
| --- | --- |
| qb*   [Quaternion](Math-Quaternion.md) | The final quaternion. |
| qm*   [Quaternion](Math-Quaternion.md) | The interpolated quaternion. |
| t*   number | The interpolation factor in the interval [0, 1]. |

* Required

### Returns

| type | description |
| --- | --- |
| [Quaternion](Math-Quaternion.md) | qm |
