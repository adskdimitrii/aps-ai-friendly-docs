# WireframesExtension

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Extensions/WireframesExtension/

---

Autodesk.Viewing.Extensions

# WireframesExtension

Provides the ability of rendering the model in wireframe mode. The method implemented is not very performant, so it’s best to avoid using it with large models.

The extension id is: `Autodesk.Viewing.Wireframes`

## [Examples](#examples)

```
viewer.loadExtension('Autodesk.Viewing.Wireframes')

```

---

# Methods

Enters wireframe mode.

Exits wireframe mode.

Whether to replace the standard materials with a solid one, or not.

## [Parameters](#parameters)

| show*   boolean |  |
| --- | --- |

* Required

### showLines(show)

Whether to render line edges or not.

## [Parameters](#id1)

| show*   boolean |  |
| --- | --- |

* Required

### setSolidMaterial(material)

Replaces the solid material.

## [Parameters](#id2)

| material*   [StandardMaterial](Scene-StandardMaterial.md), [UnlitMaterial](Scene-UnlitMaterial.md) |  |
| --- | --- |

* Required

### setLinesMaterial(material)

Replaces the line material.

## [Parameters](#id3)

| material*   [LineMaterial](Scene-LineMaterial.md) |  |
| --- | --- |

* Required

### setLightPreset(name)

Specifies the light preset to use when wireframe mode is activated.

## [Parameters](#id4)

| name*   string | the name of the light preset |
| --- | --- |

* Required
