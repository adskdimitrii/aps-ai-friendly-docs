# Render Layers

Source: https://aps.autodesk.com/en/docs/viewer/v7/developers_guide/scene_api/render-layers/

---

# Render Layers

Custom geometry often needs to render at a precise point relative to the loaded model — before it,
after it, or composited on top in a separate pass. `viewer.getRenderLayers()` gives you that control without
touching Three.js scene internals directly, and is the unified replacement for two deprecated APIs: [OverlayManager](../reference-docs/Viewing-OverlayManager.md) (custom geometry rendered always on top) and direct manipulation of `viewer.impl.scene` / `sceneAfter` (geometry injected before or after the main scene). Render
layers give you explicit, named control over *when* in the rendering pipeline your content is
drawn. Each layer is identified by a string name and configured with a `renderTarget` and a `renderOrder` that together determine its draw position.

Two targets cover the common cases. Setting `renderTarget: 'main'` places a layer in the main
render pass, where it **shares the main depth buffer** — a positive `renderOrder` draws it after
the loaded model, but model geometry in front still occludes it (the replacement for writing to `viewer.impl.sceneAfter`). Use a negative `renderOrder` to draw *before* the model instead — the `viewer.impl.scene` replacement. With `renderTarget: 'overlay'` models are rendered in a separate
render loop and combined with the output of the main render target.
While overlays are always updated with the main pass, they can also be refreshed independently.
This is interesting for heavy main scenes and frequent updates in the overlays like with animations.

This example loads a model and gives you two custom layers over it: a `main-pass` layer
(`renderTarget: 'main'`, `renderOrder: 1`) and an `overlay` layer
(`renderTarget: 'overlay'`). Each **Add** button drops a shape onto its layer — warm colors on
the main pass, green colors on the overlay — so you can compare the two. All instances continuously
bob up and down. The main-pass shapes only move when refreshing with clear or moving the camera, while the overlay
shapes update also without a main clear.

The **refresh mode** combo box allows you to choose whether to call [Viewer3D.refresh](../reference-docs/Viewing-Viewer3D.md#refresh/) with clear or without.

**Migrating from deprecated APIs:**

- If you are migrating from [OverlayManager](../reference-docs/Viewing-OverlayManager.md), use `renderTarget: 'overlay'`.
- If you were writing to `viewer.impl.scene`, use `renderTarget: 'main'` with a negative `renderOrder` to draw before the model.
- If you were writing to `viewer.impl.sceneAfter`, use `renderTarget: 'main'` with a positive `renderOrder` to draw after the model.
[https://codepen.io/editor/autodesk-platform-services/embed/019f70c2-710a-70b2-8982-bdc792f235d2?default-tab=js%2Cresult&amp;theme-id=-3](https://codepen.io/editor/autodesk-platform-services/embed/019f70c2-710a-70b2-8982-bdc792f235d2?default-tab=js%2Cresult&amp;theme-id=-3)

## [Source](#source)

**Creating the layers**

Each layer is created with `viewer.getRenderLayers().create(id, options)`, then a [Model](../reference-docs/Viewing-Model.md) is registered to
it with `viewer.getRenderLayers().addModel(model, id)`. Give each layer its own [Model](../reference-docs/Viewing-Model.md) so its
instances can be added, colored, and transformed independently.

```
const renderLayers = viewer.getRenderLayers();
const mainModel = new Autodesk.Viewing.Model();
renderLayers.create(
  'main-pass', { renderTarget: 'main', renderOrder: 1 }
);
renderLayers.addModel(mainModel, 'main-pass');

const overlayModel = new Autodesk.Viewing.Model();
renderLayers.create(
  'overlay', { renderTarget: 'overlay', renderOrder: 1 }
);
renderLayers.addModel(overlayModel, 'overlay');

```

Show More
