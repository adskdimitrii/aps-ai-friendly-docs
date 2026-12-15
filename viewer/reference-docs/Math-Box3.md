# Box3

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Box3/

---

Autodesk.Viewing.Math

# Box3

## [new Box3(min, max)](#new-box3-min-max)

Represents a 3D axis-aligned bounding box.

### Parameters

| min   [Vector3](Math-Vector3.md) | The minimum (lower) corner. Defaults to (+Infinity, +Infinity, +Infinity). |
| --- | --- |
| max   [Vector3](Math-Vector3.md) | The maximum (upper) corner. Defaults to (-Infinity, -Infinity, -Infinity). |

# Properties

| min   [Vector3](Math-Vector3.md) | The minimum (lower) corner of the box. |
| --- | --- |
| max   [Vector3](Math-Vector3.md) | The maximum (upper) corner of the box. |

# Methods

## [set(min, max)](#set-min-max)

Set the min and max corners of this box.

### Parameters

| min*   [Vector3](Math-Vector3.md) | The minimum corner. |
| --- | --- |
| max*   [Vector3](Math-Vector3.md) | The maximum corner. |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [setFromPoints(points)](#setfrompoints-points)

Set this box to enclose the given points.

### Parameters

| points*   Array.<Vector3> | The points to enclose. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [setFromArray(array, offset)](#setfromarray-array-offset)

Set this box from six consecutive numbers in an array: min x, y, z then max x, y, z.

### Parameters

| array*   Array.<number> | The source array. |
| --- | --- |
| offset*   number | The offset into the array. |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [copyToArray(array, offset)](#copytoarray-array-offset)

Write this box into an array as six consecutive numbers: min x, y, z then max x, y, z.

### Parameters

| array*   Array.<number> | The target array. |
| --- | --- |
| offset*   number | The offset into the array. |

* Required

## [setFromCenterAndSize(center, size)](#setfromcenterandsize-center-size)

Set this box from a center point and a size vector.

### Parameters

| center*   [Vector3](Math-Vector3.md) | The center point. |
| --- | --- |
| size*   [Vector3](Math-Vector3.md) | The size of the box along each axis. |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [clone()](#clone)

Create a clone of this box.

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A new box with the same min and max. |

## [copy(box)](#copy-box)

Copy the components from another box.

### Parameters

| box*   [Box3](Math-Box3.md) | The box to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [makeEmpty()](#makeempty)

Set this box to the empty box. Min components become +Infinity, max components become -Infinity.

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [isEmpty()](#isempty)

Check whether this box is empty (any max component is less than its min component).

### Returns

| type | description |
| --- | --- |
| boolean | True if this box has no volume. |

## [isFinite()](#isfinite)

Check whether every component of both corners is a finite number. This does not overlap with isEmpty(): comparisons against NaN are always false, so a box with NaN corners reports as non-empty.

### Returns

| type | description |
| --- | --- |
| boolean | True if no corner component is NaN or an infinity. |

## [getCenter(optionalTarget)](#getcenter-optionaltarget)

Get the center point of this box. Returns (0, 0, 0) for an empty box.

### Parameters

| optionalTarget   [Vector3](Math-Vector3.md) | Optional output vector. If omitted, a new vector is created. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | The center of the box. |

## [getSize(optionalTarget)](#getsize-optionaltarget)

Get the size of this box along each axis (max - min).

### Parameters

| optionalTarget   [Vector3](Math-Vector3.md) | Optional output vector. If omitted, a new vector is created. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | The size of the box along each axis. |

## [expandByPoint(point)](#expandbypoint-point)

Expand this box to include the given point.

### Parameters

| point*   [Vector3](Math-Vector3.md) | The point to include. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [expandByVector(vector)](#expandbyvector-vector)

Expand this box by the given vector. Min is moved by -vector and max by +vector.

### Parameters

| vector*   [Vector3](Math-Vector3.md) | The vector to expand by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [expandByScalar(scalar)](#expandbyscalar-scalar)

Expand this box uniformly by the given scalar. Min is moved by -scalar and max by +scalar on every axis.

### Parameters

| scalar*   number | The scalar amount to expand by. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [containsPoint(point)](#containspoint-point)

Check whether this box contains the given point.

### Parameters

| point*   [Vector3](Math-Vector3.md) | The point to test. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the point lies inside or on the boundary of this box. |

## [containsBox(box)](#containsbox-box)

Check whether this box fully contains another box.

### Parameters

| box*   [Box3](Math-Box3.md) | The box to test. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the given box lies entirely within this box. |

## [getParameter(point, optionalTarget)](#getparameter-point-optionaltarget)

Get the relative position of a point inside this box, in the range [0, 1] per axis when the point lies inside the box.

### Parameters

| point*   [Vector3](Math-Vector3.md) | The point to evaluate. |
| --- | --- |
| optionalTarget   [Vector3](Math-Vector3.md) | Optional output vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | The relative position per axis. |

## [intersectsBox(box)](#intersectsbox-box)

Check whether this box intersects another box.

### Parameters

| box*   [Box3](Math-Box3.md) | The box to test. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the boxes overlap. |

## [clampPoint(point, optionalTarget)](#clamppoint-point-optionaltarget)

Clamp the given point to lie inside this box, component-wise.

### Parameters

| point*   [Vector3](Math-Vector3.md) | The point to clamp. |
| --- | --- |
| optionalTarget   [Vector3](Math-Vector3.md) | Optional output vector. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector3](Math-Vector3.md) | The clamped point. |

## [distanceToPoint(point)](#distancetopoint-point)

Compute the shortest distance from a point to this box. Returns 0 for points inside the box.

### Parameters

| point*   [Vector3](Math-Vector3.md) | The point. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The distance from the point to the box. |

## [intersect(box)](#intersect-box)

Set this box to the intersection of itself and another box.

### Parameters

| box*   [Box3](Math-Box3.md) | The other box. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [union(box)](#union-box)

Set this box to the union of itself and another box.

### Parameters

| box*   [Box3](Math-Box3.md) | The other box. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [applyMatrix4(matrix)](#applymatrix4-matrix)

Transform this box by a 4x4 affine matrix. The resulting box is the axis-aligned bounding box of the transformed corners.

### Parameters

| matrix*   [Matrix4](Math-Matrix4.md) | The matrix to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [translate(offset)](#translate-offset)

Translate this box by the given offset.

### Parameters

| offset*   [Vector3](Math-Vector3.md) | The translation offset. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box3](Math-Box3.md) | A reference to this box. |

## [equals(box)](#equals-box)

Check whether this box equals another box (component-wise).

### Parameters

| box*   [Box3](Math-Box3.md) | The box to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the boxes are equal. |

## [getBoundingSphere(optionalTarget)](#getboundingsphere-optionaltarget)

Computes the smallest bounding sphere for this axis-aligned box.

### Parameters

| optionalTarget   Sphere | Optional output sphere. If omitted, a new sphere is created. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| Sphere | The bounding sphere, centered at the box center with half the box diagonal as radius. |
