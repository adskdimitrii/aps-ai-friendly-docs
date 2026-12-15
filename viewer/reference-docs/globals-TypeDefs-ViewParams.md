# ViewParams

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/globals/TypeDefs/ViewParams/

---

Type Definitions

# ViewParams

Describes a camera view. An [Camera](Viewing-Camera.md) can be used as ViewParams.

# Properties

| position   [Vector3](Math-Vector3.md) | Camera position. |
| --- | --- |
| target   [Vector3](Math-Vector3.md) | Point the camera is looking at. |
| up   [Vector3](Math-Vector3.md) | Up vector of the camera. |
| fov   number | Vertical field of view in degrees. Only used for perspective projection. |
| isPerspective   boolean | True for perspective projection, false for orthographic projection. For orthographic projection, the height of the visible area equals the distance between position and target. |
| orthoScale   number | Height of the visible area for orthographic projection. If specified, the distance between position and target is adjusted to match. Only used for orthographic projection. |
