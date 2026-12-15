# Matrix3

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Matrix3/

---

Autodesk.Viewing.Math

# Matrix3

## [new Matrix3()](#new-matrix3)

Represents a 3x3 matrix.

# Properties

| elements   Float32Array | A column-major list of matrix values. Precision is set on construction. |
| --- | --- |

# Methods

## [set(n11, n12, n13, n21, n22, n23, n31, n32, n33)](#set-n11-n12-n13-n21-n22-n23-n31-n32-n33)

Set the components of this matrix.

### Parameters

| n11*   number | Component 1-1. |
| --- | --- |
| n12*   number | Component 1-2. |
| n13*   number | Component 1-3. |
| n21*   number | Component 2-1. |
| n22*   number | Component 2-2. |
| n23*   number | Component 2-3. |
| n31*   number | Component 3-1. |
| n32*   number | Component 3-2. |
| n33*   number | Component 3-3. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [identity()](#identity)

Set this matrix to the identity matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [copy(m)](#copy-m)

Copy the components from another matrix.

### Parameters

| m*   [Matrix3](Math-Matrix3.md) | The matrix to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [multiplyScalar(s)](#multiplyscalar-s)

Multiply this matrix by a scalar.

### Parameters

| s*   number | The scalar to multiply by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [determinant()](#determinant)

Calculate the determinant of this matrix.

### Returns

| type | description |
| --- | --- |
| number | The determinant. |

## [getInverse(matrix, throwOnInvertible)](#getinverse-matrix-throwoninvertible)

Set this matrix to the inverse of a 4x4 matrix.

### Parameters

| matrix*   [Matrix4](Math-Matrix4.md) | The 4x4 matrix to invert. |
| --- | --- |
| throwOnInvertible   boolean | Whether to throw an error if not invertible. |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [invert()](#invert)

Inverts this matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [makeRotationFromQuaternion(q)](#makerotationfromquaternion-q)

Set this matrix to a rotation matrix from a quaternion.

### Parameters

| q*   [Quaternion](Math-Quaternion.md) | The quaternion to set the rotation from. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [transpose()](#transpose)

Transpose this matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [getNormalMatrix(m)](#getnormalmatrix-m)

Set this matrix to the normal matrix (inverse transpose) of a Matrix4.

### Parameters

| m*   [Matrix4](Math-Matrix4.md) | The Matrix4 to convert. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [fromArray(array)](#fromarray-array)

Set this matrix from an 9-element array.

### Parameters

| array*   Array.<number> | The source array. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A reference to this matrix. |

## [toArray()](#toarray)

Convert this matrix to an array.

### Returns

| type | description |
| --- | --- |
| Array.<number> | The array containing the matrix elements. |

## [clone()](#clone)

Create a clone of this matrix.

### Returns

| type | description |
| --- | --- |
| [Matrix3](Math-Matrix3.md) | A new matrix with the same components. |
