# APS Viewer Friendly Docs

This document does not link to all references. If you can't find what you're looking for here, look in the `./http-docs/` to see ALL API endpoints.

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The viewer domain documents the APS Viewer (Viewer SDK): a developer guide (43 files) and an API reference (136 files). There are no HTTP or how-to docs in this domain.

### Getting started and core concepts (~6 files)
Overview, requirements and glossary, plus the minimal HTML setup for loading the viewer.
- [Overview](developers-guide-docs/overview.md)
- [Requirements](developers-guide-docs/requirements.md)
- [Glossary](developers-guide-docs/glossary.md)
- [Starting HTML](developers-guide-docs/viewer_basics-starting-html.md)

### Viewer basics (~7 files)
Events, extensions, feature flags, toolbar buttons, the glTF extension and the diff tool.
- [Events](developers-guide-docs/viewer_basics-events.md)
- [Extensions](developers-guide-docs/viewer_basics-extensions.md)
- [Feature flags](developers-guide-docs/viewer_basics-feature-flags.md)
- [Toolbar button](developers-guide-docs/viewer_basics-toolbar-button.md)
- [glTF extension](developers-guide-docs/viewer_basics-GLTFExtension.md)
- [Diff tool](developers-guide-docs/viewer_basics-difftool.md)

### Advanced options (~10 files)
Aggregated view, custom geometry, selective loading, profiles, property database queries and the scene builder. Also includes four Edit2D guides (setup, use, customize, manual).
- [Aggregated view](developers-guide-docs/advanced_options-aggregated-view.md)
- [Selective loading](developers-guide-docs/advanced_options-selective-loading.md)
- [Property database queries](developers-guide-docs/advanced_options-propdb-queries.md)
- [Profiles](developers-guide-docs/advanced_options-profiles.md)
- [Custom geometry](developers-guide-docs/advanced_options-custom-geometry.md)
- [Scene builder](developers-guide-docs/advanced_options-scene-builder.md)
- [Edit2D setup](developers-guide-docs/advanced_options-edit2d-setup.md)
- [Edit2D use](developers-guide-docs/advanced_options-edit2d-use.md)

### Scene API guides (~16 files)
Tutorials for building custom 3D scenes: concepts, geometry factory, buffers, hierarchies, instances, materials (standard, unlit, line, points), render layers and visibility states.
- [Concepts](developers-guide-docs/scene_api-concepts.md)
- [Hello triangle](developers-guide-docs/scene_api-hello-triangle.md)
- [Geometry factory](developers-guide-docs/scene_api-geometry-factory.md)
- [Working with buffers](developers-guide-docs/scene_api-working-with-buffers.md)
- [Building a hierarchy](developers-guide-docs/scene_api-building-a-hierarchy.md)
- [Managing instances](developers-guide-docs/scene_api-managing-instances.md)
- [Standard material](developers-guide-docs/scene_api-standard-material.md)
- [Render layers](developers-guide-docs/scene_api-render-layers.md)
- [Visibility states](developers-guide-docs/scene_api-visibility-states.md)

### Interactive examples (6 files)
Six runnable examples, from [Example 1](developers-guide-docs/interactive_examples-example_1.md) to [Example 6](developers-guide-docs/interactive_examples-example_6.md).

### Core viewer API reference (~45 files)
Main classes in the `Viewing-*` set, covering viewer, document, model, camera, navigation, tools, extensions, property database, object tree, preferences, profiles, feature flags and screen modes.
- [Viewer3D](reference-docs/Viewing-Viewer3D.md)
- [GuiViewer3D](reference-docs/Viewing-GuiViewer3D.md)
- [Document](reference-docs/Viewing-Document.md)
- [Model](reference-docs/Viewing-Model.md)
- [BubbleNode](reference-docs/Viewing-BubbleNode.md)
- [Extension](reference-docs/Viewing-Extension.md)
- [ExtensionManager](reference-docs/Viewing-ExtensionManager.md)
- [ToolController](reference-docs/Viewing-ToolController.md)
- [PropertyDatabase](reference-docs/Viewing-PropertyDatabase.md)
- [ObjectTree](reference-docs/Viewing-ObjectTree.md)
- [AggregatedView](reference-docs/Viewing-AggregatedView.md)
- [FileLoader](reference-docs/Viewing-FileLoader.md)
- [Error codes](reference-docs/ErrorCodes.md)

### Built-in extensions reference (~34 files)
One page per extension (`Extensions-*`), including Measure, Section, Markups, Edit2D, Explode, BimWalk, Minimap, PDF, glTF, ModelBuilder and SceneBuilder.
- [MeasureExtension](reference-docs/Extensions-MeasureExtension.md)
- [SectionExtension](reference-docs/Extensions-SectionExtension.md)
- [MarkupsCore](reference-docs/Extensions-MarkupsCore.md)
- [Edit2DExtension](reference-docs/Extensions-Edit2DExtension.md)
- [BimWalkExtension](reference-docs/Extensions-BimWalkExtension.md)
- [SnappingExtension](reference-docs/Extensions-SnappingExtension.md)
- [SceneBuilder](reference-docs/Extensions-SceneBuilder.md)
- [glTF](reference-docs/Extensions-glTF.md)

### Scene and math reference (~21 files)
- **Scene (`Scene-*`, ~12 files):** buffer geometry, nodes, instances, materials, color and texture. See [BufferGeometry](reference-docs/Scene-BufferGeometry.md), [GeometryFactory](reference-docs/Scene-GeometryFactory.md), [Node3D](reference-docs/Scene-Node3D.md) and [StandardMaterial](reference-docs/Scene-StandardMaterial.md).
- **Math (`Math-*`, 9 files):** vectors, matrices, quaternion and boxes. See [Vector3](reference-docs/Math-Vector3.md), [Matrix4](reference-docs/Math-Matrix4.md), [Box3](reference-docs/Math-Box3.md) and [Quaternion](reference-docs/Math-Quaternion.md).

### UI and snapping reference (~16 files)
UI components (`UI-*`): toolbar, buttons, docking and property panels, trees, data tables and context menus. Also includes `Snapping-Snapper` and `MeasureCommon-SnapResult`.
- [ToolBar](reference-docs/UI-ToolBar.md)
- [DockingPanel](reference-docs/UI-DockingPanel.md)
- [PropertyPanel](reference-docs/UI-PropertyPanel.md)
- [Snapper](reference-docs/Snapping-Snapper.md)

### Global types and properties (~28 files)
Typedefs and constants (`globals-*`) for configuration and callbacks: init, load, viewer config, settings, selection, intersection, snap providers, plus the `LMV_*` global properties.
- [InitOptions](reference-docs/globals-TypeDefs-InitOptions.md)
- [LoadOptions](reference-docs/globals-TypeDefs-LoadOptions.md)
- [ViewerConfig](reference-docs/globals-TypeDefs-ViewerConfig.md)
- [Settings](reference-docs/globals-TypeDefs-Settings.md)
- [Intersection](reference-docs/globals-TypeDefs-Intersection.md)
- [LMV_VIEWER_VERSION](reference-docs/globals-Properties-LMV_VIEWER_VERSION.md)
<!-- GENERATED:CONTENT_SUMMARY:END -->
