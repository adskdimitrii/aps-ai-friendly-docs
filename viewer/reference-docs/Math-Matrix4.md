# Matrix4

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Matrix4/

---

Autodesk.Viewing.Math

# Matrix4

## [new Matrix4(useDoublePrecision)](#new-matrix4-usedoubleprecision)

Represents a 4x4 matrix

### Parameters

| useDoublePrecision   boolean | Whether to use double precision (Float64Array) or single precision (Float32Array) |
| --- | --- |

# Properties

| elements   Float32Array, Float64Array | A column-major list of matrix values. Precision is set on construction. |
| --- | --- |
| isDoublePrecision   boolean | Whether the matrix uses double precision (Float64Array) or single precision (Float32Array). |

# Methods

## [set(n11, n12, n13, n14, n21, n22, n23, n24, n31, n32, n33, n34, n41, n42, n43, n44)](#set-n11-n12-n13-n14-n21-n22-n23-n24-n31-n32-n33-n34-n41-n42-n43-n44)

Set the components of this matrix.

### Parameters

| n11*   number | Component 1-1. |
| --- | --- |
| n12*   number | Component 1-2. |
| n13*   number | Component 1-3. |
| n14*   number | Component 1-4. |
| n21*   number | Component 2-1. |
| n22*   number | Component 2-2. |
| n23*   number | Component 2-3. |
| n24*   number | Component 2-4. |
| n31*   number | Component 3-1. |
| n32*   number | Component 3-2. |
| n33*   number | Component 3-3. |
| n34*   number | Component 3-4. |
| n41*   number | Component 4-1. |
| n42*   number | Component 4-2. |
| n43*   number | Component 4-3. |
| n44*   number | Component 4-4. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [identity()](#identity)

Set this matrix to the identity matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [copy(m)](#copy-m)

Copy the components from another matrix.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The matrix to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [makeRotationFromQuaternion(q)](#makerotationfromquaternion-q)

Set this matrix to a rotation matrix from a quaternion.

### Parameters

| q*   [Quaternion](Math-Quaternion.md) | The quaternion. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [multiply(n)](#multiply-n)

Multiply this matrix by another matrix.

### Parameters

| n*   [Matrix4](Math-Matrix4.md) | The matrix to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [multiplyMatrices(a, b)](#multiplymatrices-a-b)

Set this matrix to the product of two matrices.

### Parameters

| a*   [Matrix4](Math-Matrix4.md) | The first matrix. |
| --- | --- |
| b*   [Matrix4](Math-Matrix4.md) | The second matrix. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [multiplyScalar(s)](#multiplyscalar-s)

Multiply this matrix by a scalar.

### Parameters

| s*   number | The scalar to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [determinant()](#determinant)

Calculate the determinant of this matrix.

### Returns

| type | description |
| --- | --- |
| number | The determinant. |

## [transpose()](#transpose)

Transpose this matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [setPosition(v)](#setposition-v)

Set the position component of this matrix.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The position vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [invert()](#invert)

Invert this matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [scale(v)](#scale-v)

Scales the first column by v.x, the second column by v.y and the third column by v.z.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The scale vector. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [getMaxScaleOnAxis()](#getmaxscaleonaxis)

Get the maximum scale value on any axis.

### Returns

| type | description |
| --- | --- |
| number | The maximum scale. |

## [makeTranslation(x, y, z)](#maketranslation-x-y-z)

Set this matrix to a translation matrix.

### Parameters

| x*   number | The x translation. |
| --- | --- |
| y*   number | The y translation. |
| z*   number | The z translation. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [makeRotationX(theta)](#makerotationx-theta)

Set this matrix to a rotation matrix around the X axis.

### Parameters

| theta*   number | The rotation angle in radians. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [makeRotationY(theta)](#makerotationy-theta)

Set this matrix to a rotation matrix around the Y axis.

### Parameters

| theta*   number | The rotation angle in radians. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [makeRotationZ(theta)](#makerotationz-theta)

Set this matrix to a rotation matrix around the Z axis.

### Parameters

| theta*   number | The rotation angle in radians. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [makeRotationAxis(axis, angle)](#makerotationaxis-axis-angle)

Set this matrix to a rotation matrix around an arbitrary axis.

### Parameters

| axis*   [Vector3](Math-Vector3.md) | The rotation axis. |
| --- | --- |
| angle*   number | The rotation angle in radians. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [makeScale(x, y, z)](#makescale-x-y-z)

Set this matrix to a scale matrix.

### Parameters

| x*   number | The x scale. |
| --- | --- |
| y*   number | The y scale. |
| z*   number | The z scale. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [lookAt(eye, target, up)](#lookat-eye-target-up)

Set this matrix to a look-at matrix.

### Parameters

| eye*   [Vector3](Math-Vector3.md) | The eye position. |
| --- | --- |
| target*   [Vector3](Math-Vector3.md) | The target position. |
| up*   [Vector3](Math-Vector3.md) | The up vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [compose(position, quaternion, scale)](#compose-position-quaternion-scale)

Compose this matrix from position, quaternion and scale.

### Parameters

| position*   [Vector3](Math-Vector3.md) | The position. |
| --- | --- |
| quaternion*   [Quaternion](Math-Quaternion.md) | The rotation quaternion. |
| scale*   [Vector3](Math-Vector3.md) | The scale. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [decompose(position, quaternion, scale)](#decompose-position-quaternion-scale)

Decompose this matrix into position, quaternion and scale.

### Parameters

| position*   [Vector3](Math-Vector3.md) | The output position. |
| --- | --- |
| quaternion*   [Quaternion](Math-Quaternion.md) | The output rotation quaternion. |
| scale*   [Vector3](Math-Vector3.md) | The output scale. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [transformPoint(pt)](#transformpoint-pt)

Transform a point by this matrix.

### Parameters

| pt*   [Vector3](Math-Vector3.md) | The point to transform. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | The transformed point. |

## [transformDirection(v)](#transformdirection-v)

Transform a direction vector by this matrix.

### Parameters

| v*   [Vector3](Math-Vector3.md) | The direction vector to transform. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | The transformed direction vector. |

## [equals(matrix)](#equals-matrix)

Check if this matrix equals another matrix.

### Parameters

| matrix*   [Matrix4](Math-Matrix4.md) | The matrix to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the matrices are equal. |

## [fromArray(array)](#fromarray-array)

Set this matrix from an 16 element array.

### Parameters

| array*   Array.<number> | The source array. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A reference to this matrix. |

## [toArray()](#toarray)

Convert this matrix to an 16 element array.

### Returns

| type | description |
| --- | --- |
| Array.<number> | The array containing the matrix elements. |

## [clone()](#clone)

Create a clone of this matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A new matrix with the same components. |

## [getRotationMatrixAligningVectors(from, to, epsilon)](#getrotationmatrixaligningvectors-from-to-epsilon)

Computes a rotation matrix that aligns direction vector `from` onto `to`.

### Parameters

| from*   [Vector3](Math-Vector3.md) | Source direction vector. |
| --- | --- |
| to*   [Vector3](Math-Vector3.md) | Target direction vector. |
| epsilon   number | Tolerance used for parallelism checks. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix4](Math-Matrix4.md) | A rotation-only matrix (no translation). |
