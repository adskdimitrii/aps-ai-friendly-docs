# ViewCubeUi

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/ViewCubeUi/

---

Autodesk.Viewing.Extensions

# ViewCubeUi

Create the UI for the view cube.

The extension id is: `Autodesk.ViewCubeUi`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.ViewCubeUi');

```

---

# Methods

Show or hide the view cube element. This also applies to the home button.

## [Parameters](#parameters)

| show*   boolean | If set to false, the view cube and the home button will become invisible. |
| --- | --- |

* Required

### setViewType(viewType)

Set the viewCube view type.

## [Parameters](#id1)

| viewType*   number | One of [VIEW_TYPES](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#VIEW_TYPES/). |
| --- | --- |

* Required

### showTriad(show)

Show the x,y,z axes of the view cube.

## [Parameters](#id2)

| show*   boolean | if set to true, the view cube axes will be shown. |
| --- | --- |

* Required

### setViewCube(face)

Set the face of ViewCube and apply camera transformation according to it.

## [Parameters](#id3)

| face*   string | The face name of ViewCube. The name can contain multiple face names, the format should be `"[front/back], [top/bottom], [left/right]"`. |
| --- | --- |

* Required

## [Examples](#id4)

```
viewer.setViewCube('front top right');
 viewer.setViewCube('bottom left');
 viewer.setViewCube('back');

```

---

### displayHomeButton(show)

Hides the Home button next to the ViewCube.

## [Parameters](#id5)

| show*   boolean |  |
| --- | --- |

* Required

### displayViewCube(display, updatePrefs)

Display the view cube. This will not effect the home button.

## [Parameters](#id6)

| display*   boolean | if set to false the view cube element will be invisible |
| --- | --- |
| updatePrefs*   boolean | update the view cube preference |

* Required

### localize()

Localize the view cube

### showCompass(show)

Shows or hides the view cube compass.

## [Parameters](#id7)

| show   boolean | Whether to show the compass. |
| --- | --- |

### setCompassRotation(radians)

Sets the rotation of the view cube compass.

## [Parameters](#id8)

| radians   number | Angle of north in radians, relative to the front. |
| --- | --- |

### refreshCube()

Refresh the view cube
