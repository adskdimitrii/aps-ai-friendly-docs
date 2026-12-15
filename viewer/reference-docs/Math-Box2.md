# Box2

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Math/Box2/

---

Autodesk.Viewing.Math

# Box2

## [new Box2(min, max)](#new-box2-min-max)

Represents a 2D axis-aligned bounding box.

### Parameters

| min   [Vector2](Math-Vector2.md) | The minimum (lower-left) corner. Defaults to (+Infinity, +Infinity). |
| --- | --- |
| max   [Vector2](Math-Vector2.md) | The maximum (upper-right) corner. Defaults to (-Infinity, -Infinity). |

# Properties

| min   [Vector2](Math-Vector2.md) | The minimum (lower-left) corner of the box. |
| --- | --- |
| max   [Vector2](Math-Vector2.md) | The maximum (upper-right) corner of the box. |

# Methods

## [set(min, max)](#set-min-max)

Sets the min and max corners of this box.

### Parameters

| min*   [Vector2](Math-Vector2.md) | The minimum corner. |
| --- | --- |
| max*   [Vector2](Math-Vector2.md) | The maximum corner. |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [setFromPoints(points)](#setfrompoints-points)

Sets this box to the minimum bounding box that contains all the given points.

### Parameters

| points*   Array.<Vector2> | Array of points to enclose. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [setFromCenterAndSize(center, size)](#setfromcenterandsize-center-size)

Sets this box from a center point and a size vector.

### Parameters

| center*   [Vector2](Math-Vector2.md) | The center point. |
| --- | --- |
| size*   [Vector2](Math-Vector2.md) | The width and height. |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [copy(box)](#copy-box)

Copies the min and max from the given box into this box.

### Parameters

| box*   [Box2](Math-Box2.md) | The box to copy. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [makeEmpty()](#makeempty)

Makes this box empty (min > max).

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [isEmpty()](#isempty)

Returns true if this box is empty (min > max in any axis).

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [getCenter(optionalTarget)](#getcenter-optionaltarget)

Returns the center point of this box.

### Parameters

| optionalTarget   [Vector2](Math-Vector2.md) | Optional vector to store the result. |
| --- | --- |

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | The center point. |

## [getSize(target)](#getsize-target)

Returns the width and height of this box as a Vector2.

### Parameters

| target*   [Vector2](Math-Vector2.md) | Vector to store the result. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | The size (width, height). |

## [expandByPoint(point)](#expandbypoint-point)

Expands this box to include the given point.

### Parameters

| point*   [Vector2](Math-Vector2.md) | The point to include. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [expandByVector(vector)](#expandbyvector-vector)

Expands each dimension of this box by the given vector.

### Parameters

| vector*   [Vector2](Math-Vector2.md) | The amount to expand in each dimension. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [expandByScalar(scalar)](#expandbyscalar-scalar)

Expands each dimension of this box by the given scalar.

### Parameters

| scalar*   number | The amount to expand. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [containsPoint(point)](#containspoint-point)

Returns true if the given point lies within or on the boundary of this box.

### Parameters

| point*   [Vector2](Math-Vector2.md) | The point to test. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [containsBox(box)](#containsbox-box)

Returns true if this box entirely contains the given box.

### Parameters

| box*   [Box2](Math-Box2.md) | The box to test. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [getParameter(point, optionalTarget)](#getparameter-point-optionaltarget)

Returns a point as a proportion of this box’s width and height (0–1 range).

### Parameters

| point*   [Vector2](Math-Vector2.md) | The point to parameterize. |
| --- | --- |
| optionalTarget   [Vector2](Math-Vector2.md) | Optional vector to store the result. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | The parameterized point. |

## [intersectsBox(box)](#intersectsbox-box)

Returns true if the given box intersects this box.

### Parameters

| box*   [Box2](Math-Box2.md) | The box to test. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [clampPoint(point, optionalTarget)](#clamppoint-point-optionaltarget)

Clamps the given point to lie within this box.

### Parameters

| point*   [Vector2](Math-Vector2.md) | The point to clamp. |
| --- | --- |
| optionalTarget   [Vector2](Math-Vector2.md) | Optional vector to store the result. |

* Required

### Returns

| type | description |
| --- | --- |
| [Vector2](Math-Vector2.md) | The clamped point. |

## [distanceToPoint(point)](#distancetopoint-point)

Returns the distance from the given point to the nearest edge of this box (0 if inside).

### Parameters

| point*   [Vector2](Math-Vector2.md) | The point to measure from. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| number | The distance. |

## [intersect(box)](#intersect-box)

Shrinks this box to the intersection of this box and the given box.

### Parameters

| box*   [Box2](Math-Box2.md) | The box to intersect with. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [union(box)](#union-box)

Expands this box to contain the union of this box and the given box.

### Parameters

| box*   [Box2](Math-Box2.md) | The box to union with. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [translate(offset)](#translate-offset)

Translates this box by the given offset.

### Parameters

| offset*   [Vector2](Math-Vector2.md) | The offset to apply. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | This box. |

## [equals(box)](#equals-box)

Returns true if the given box has the same min and max as this box.

### Parameters

| box*   [Box2](Math-Box2.md) | The box to compare. |
| --- | --- |

* Required

### Returns

| type | description |
| --- | --- |
| boolean |  |

## [clone()](#clone)

Returns a new Box2 with the same min and max as this box.

### Returns

| type | description |
| --- | --- |
| [Box2](Math-Box2.md) | A new clone. |
