# InternalMaterial

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Scene/InternalMaterial/

---

Autodesk.Viewing.Scene

# InternalMaterial

Opaque reference to a material that is not part of the public API, e.g. a material created by a model loader. It does not allow changing material parameters, but it can be passed to [InstanceCollection3D#setMaterial](Scene-InstanceCollection3D.md#setMaterial/) or [InstanceCollection3D#add](Scene-InstanceCollection3D.md#add/) to apply the same material to other instances of the same model. In v7, non-public materials are returned as is, so the viewer never creates an InternalMaterial.
