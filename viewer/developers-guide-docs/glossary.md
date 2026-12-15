# Glossary of Terms

Source: https://aps.autodesk.com/en/docs/viewer/v7/developers_guide/glossary/

---

# Glossary of Terms

| Term | Definition |
| --- | --- |
| access token | An access token (sometimes just “token” or “bearer token”) is a credential used by an application to access an API.   The Authentication API returns an access token at the end of a successful authentication flow.       The Viewer requires access tokens that have a scope of `viewables:read`.       For more information, see the [Authentication API Basics](https://aps.autodesk.com/en/docs/oauth/v2/overview/basics/) and [Scopes](https://aps.autodesk.com/en/docs/oauth/v2/overview/scopes/) sections. |
| canvas | An HTML element used as a target for rendering the Viewer SDK. |
| dbId | The ID of an object linking it to its metadata in the properties database. The dbId is also needed to call Viewer SDK methods; for example, the function used to hide objects in the model expects a list of dbIds as its argument. |
| document | The file for the model you want to load. The doc gives access to the root and provides a method for finding elements by id. To learn more, see [Document](../reference-docs/Viewing-Document.md). |
| extensions | A piece of JavaScript code that is optionally loaded at runtime to extend or modify Viewer SDK’s behavior.       Some extensions are bundled with Viewer SDK, and developers can write their own extensions for specific use cases. |
| fragID | The ID for an individual fragment of a Viewer SDK model. *Legacy term* — superseded by *instance id* in Scene API docs. |
| fragment | A part of an object with specific geometry and material; a single object consists of one or more fragments. For example, a door object may consist of a door knob (with brass material) and a door frame (with wood material).   *Legacy term* — the Scene API calls this concept an *instance*. |
| geometry node | The smallest selectable element of a model in Viewer SDK (e.g. a door). This is also known as an *object*. |
| ghosting | A feature that makes selected nodes in a model transparent, allowing other nodes to become more prominent. |
| headless | Viewer SDK without UI elements; only the 3D render canvas. |
| highlighting | The act of changing the way an object is drawn to make it standout. The Viewer SDK will highlight objects when they are selected and when the user mouses over them. Theming is another way to highlight objects available to applications. |
| instance | The central renderable unit of the Scene API: a combination of geometry, material, transform, and visibility. Created and addressed by id via `InstanceCollection3D`. One object can consist of multiple instances (e.g. a door’s knob and frame are separate instances). |
| markup | An extension for annotating viewables. |
| manifest | The result of a translation process, a structured collection of resources (e.g., model geometry, thumbnails, camera views) used by Viewer SDK.       Get a manifest using the [GET :urn/manifest](../../model-derivative/http-docs/http-urn-manifest-GET.md) endpoint.       Viewer SDK can only render viewables. |
| measure | An extension for measuring the distance between two points on the surface of a model. |
| object | A logical model component (assembly, part, etc.) identified by a `dbId`. Selectable, has property-database metadata. Viewer APIs like isolate, hide, and theming operate on objects. One object may have multiple instances. |
| object tree | The hierarchy of objects (dbIds) in a model, accessed via `model.getObjectTree()`. |
| orbit | A feature that allows users to move the camera up, down, left & right. |
| overlay | A feature that allows you to add custom geometry to the loaded model. To learn more, see the [Add Custom Geometry](advanced_options-custom-geometry.md) tutorial.   *Superseded* — use [Scene API](https://aps.autodesk.com/en/docs/viewer/v7/developers_guide/scene_api/gallery/) render layers (`viewer.getRenderLayers()`) for new work. |
| profile | A set of preferences and extensions in the Viewer SDK. Developers can create their own custom profiles and there are built-in profiles available in the Viewer SDK to bring the same user experience as Autodesk desktop products like Navisworks and Revit. |
| property database | Metadata associated with a viewable and its parts. The property database may   contain metadata for each geometry node. |
| scene | An environment where one more more models are placed. Models, cameras, and lights can be positioned or transformed in the environment’s coordinate system. |
| search | A feature for searching the viewable’s metadata, also   called *property database*. |
| section(ing) | An extension for cutting 3D models and seeing inside of them. |
| seed file | The original file that you want to visualize in Viewer SDK. |
| selection | A feature that lets users select nodes in a model. You can use selection to specify which nodes users can select and keep track of the selected nodes. |
| theming | A means to highlight objects by changing their color. |
| viewable | Either a 3D model or a 2D sheet referenced by the manifest. |
| viewcube | A tool available for 3D models that helps users orient the camera’s position. |
| viewer state | The current view of a model based on the position of the camera system’s eye. |
