# Vector3

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Vector3/

---

Autodesk.Viewing.Math

# Vector3

## [new Vector3(x, y, z)](#new-vector3-x-y-z)

A 3D vector with components x, y and z.

### Parameters

| x   number | The x component (defaults to 0). |
| --- | --- |
| y   number | The y component (defaults to 0). |
| z   number | The z component (defaults to 0). |

# Properties

| x   number | The x component of the vector. |
| --- | --- |
| y   number | The y component of the vector. |
| z   number | The z component of the vector. |

# Methods

## [set(x, y, z)](#set-x-y-z)

Set the components of this vector.

### Parameters

| x*   number | The x component. |
| --- | --- |
| y*   number | The y component. |
| z*   number | The z component. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [setX(x)](#setx-x)

Set the x component of this vector.

### Parameters

| x*   number | The x component. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [setY(y)](#sety-y)

Set the y component of this vector.

### Parameters

| y*   number | The y component. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [setZ(z)](#setz-z)

Set the z component of this vector.

### Parameters

| z*   number | The z component. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [setComponent(index, value)](#setcomponent-index-value)

Set a component by index.

### Parameters

| index*   number | The component index (0=x, 1=y, 2=z). |
| --- | --- |
| value*   number | The value to set. |

* Required

## [getComponent(index)](#getcomponent-index)

Get a component by index.

### Parameters

| index*   number | The component index (0=x, 1=y, 2=z). |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The component value. |

## [clone()](#clone)

Create a clone of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A new vector with the same components. |

## [copy(v)](#copy-v)

Copy the components from another vector.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The vector to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [add(v)](#add-v)

Add a vector to this vector.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The vector to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [addScalar(s)](#addscalar-s)

Add a scalar to each component of this vector.

### Parameters

| s*   number | The scalar to add. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [addVectors(a, b)](#addvectors-a-b)

Set this vector to the sum of two vectors.

### Parameters

| a*   [Vector3](Math-Vector3.md) | The first vector. |
| --- | --- |
| b*   [Vector3](Math-Vector3.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [addScaledVector(v, s)](#addscaledvector-v-s)

Add a scaled vector to this vector.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The vector to scale and add. |
| --- | --- |
| s*   number | The scale factor. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [sub(v)](#sub-v)

Subtract a vector from this vector.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The vector to subtract. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [subScalar(s)](#subscalar-s)

Subtract a scalar from each component of this vector.

### Parameters

| s*   number | The scalar to subtract. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [subVectors(a, b)](#subvectors-a-b)

Set this vector to the difference of two vectors.

### Parameters

| a*   [Vector3](Math-Vector3.md) | The first vector. |
| --- | --- |
| b*   [Vector3](Math-Vector3.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [multiply(v)](#multiply-v)

Multiply this vector by another vector component-wise.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The vector to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [multiplyScalar(scalar)](#multiplyscalar-scalar)

Multiply this vector by a scalar.

### Parameters

| scalar*   number | The scalar to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [multiplyVectors(a, b)](#multiplyvectors-a-b)

Set this vector to the component-wise product of two vectors.

### Parameters

| a*   [Vector3](Math-Vector3.md) | The first vector. |
| --- | --- |
| b*   [Vector3](Math-Vector3.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [applyMatrix3(m)](#applymatrix3-m)

Apply a 3x3 matrix to this vector.

### Parameters

| m*   [Matrix3](Math-Matrix3.md) | The matrix to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [applyMatrix4(m)](#applymatrix4-m)

Apply a 4x4 affine matrix to this vector.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The affine matrix to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [applyProjection(m)](#applyprojection-m)

Apply a 4x4 projection matrix to this vector.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The projection matrix to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [applyQuaternion(q)](#applyquaternion-q)

Apply a quaternion rotation to this vector.

### Parameters

| q*   [Quaternion](Math-Quaternion.md) | The quaternion to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [transformDirection(m)](#transformdirection-m)

Transform this vector interpreted as a direction by a 4x4 affine matrix.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The affine matrix to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [divide(v)](#divide-v)

Divide this vector by another vector component-wise.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The vector to divide by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [divideScalar(scalar)](#dividescalar-scalar)

Divide this vector by a scalar.

### Parameters

| scalar*   number | The scalar to divide by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [min(v)](#min-v)

Set each component to the minimum of this vector and another vector.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [max(v)](#max-v)

Set each component to the maximum of this vector and another vector.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [clamp(min, max)](#clamp-min-max)

Clamp this vector between min and max vectors.

### Parameters

| min*   [Vector3](Math-Vector3.md) | The minimum values. |
| --- | --- |
| max*   [Vector3](Math-Vector3.md) | The maximum values. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [clampScalar(minVal, maxVal)](#clampscalar-minval-maxval)

Clamp each component between scalar min and max values.

### Parameters

| minVal*   number | The minimum scalar value. |
| --- | --- |
| maxVal*   number | The maximum scalar value. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [floor()](#floor)

Apply Math.floor to each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [ceil()](#ceil)

Apply Math.ceil to each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [round()](#round)

Apply Math.round to each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [roundToZero()](#roundtozero)

Round each component toward zero (floor for positive, ceil for negative).

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [negate()](#negate)

Negate each component of this vector.

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [dot(v)](#dot-v)

Calculate the dot product of this vector and another.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The other vector. |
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

Calculate the Manhattan length (L1 norm) of this vector.

### Returns

| type | description |
| --- | --- |
| number | The Manhattan length. |

## [normalize()](#normalize)

Normalize this vector to unit length.

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [setLength(l)](#setlength-l)

Set the length of this vector. A zero vector will not be modified.

### Parameters

| l*   number | The new length. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [lerp(v, alpha)](#lerp-v-alpha)

Set this vector to the linear interpolation between this vector and another.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The target vector. |
| --- | --- |
| alpha*   number | The interpolation factor between 0 and 1. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [lerpVectors(v1, v2, alpha)](#lerpvectors-v1-v2-alpha)

Set this vector to the linear interpolation between two vectors.

### Parameters

| v1*   [Vector3](Math-Vector3.md) | The start vector. |
| --- | --- |
| v2*   [Vector3](Math-Vector3.md) | The end vector. |
| alpha*   number | The interpolation factor between 0 and 1. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [cross(v)](#cross-v)

Set this vector to the cross product of this vector and another.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [crossVectors(a, b)](#crossvectors-a-b)

Set this vector to the cross product of two vectors.

### Parameters

| a*   [Vector3](Math-Vector3.md) | The first vector. |
| --- | --- |
| b*   [Vector3](Math-Vector3.md) | The second vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [projectOnVector(vector)](#projectonvector-vector)

Project this vector onto another vector.

### Parameters

| vector*   [Vector3](Math-Vector3.md) | The vector to project onto. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [projectOnPlane(planeNormal)](#projectonplane-planenormal)

Project this vector onto a plane orthogonal to the given normal.

### Parameters

| planeNormal*   [Vector3](Math-Vector3.md) | The plane normal. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [reflect(normal)](#reflect-normal)

Reflect this vector off a plane orthogonal to the given normal.

### Parameters

| normal*   [Vector3](Math-Vector3.md) | The plane normal (assumed to have unit length). |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [distanceTo(v)](#distanceto-v)

Calculate the distance from this vector to another.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The distance. |

## [distanceToSquared(v)](#distancetosquared-v)

Calculate the squared distance from this vector to another.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The other vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The squared distance. |

## [setFromMatrixPosition(m)](#setfrommatrixposition-m)

Set this vector from the position component of a 4x4 matrix.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The matrix. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [setFromMatrixScale(m)](#setfrommatrixscale-m)

Set this vector from the scale components of a 4x4 matrix.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The matrix. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [setFromMatrixColumn(index, matrix)](#setfrommatrixcolumn-index-matrix)

Set this vector from a column of a matrix.

### Parameters

| index*   number | The column index between 0 and 3. |
| --- | --- |
| matrix*   [Matrix4](Math-Matrix4.md) | The matrix. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [equals(v)](#equals-v)

Check if this vector equals another vector.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The vector to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the vectors are equal. |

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
| [Vector3](Math-Vector3.md) | A reference to this vector. |

## [toArray(array, offset)](#toarray-array-offset)

Convert this vector to an array.

### Parameters

| array   Array.<number> | The target array. |
| --- | --- |
| offset   number | The offset into the array. |

### Returns

| type | description |
| --- | --- |
| Array.<number> | The array [x, y, z]. |

## [isFinite()](#isfinite)

Check if all components of a vector are finite.

### Returns

| type | description |
| --- | --- |
| boolean | True if all components are finite. |
