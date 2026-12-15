# APS AEC Data Model Friendly Docs

Documentation for the AEC Data Model API (GraphQL-based API for accessing BIM element data from Autodesk Construction Cloud projects).

<!-- GENERATED:CONTENT_SUMMARY:START -->
## Content Summary

The `aecdatamodel` domain documents the AEC Data Model GraphQL API: hubs, projects, folders, element groups, elements, properties, geometry, and diffs. It has 164 files in two subdirectories: `how-to-docs/` (24 tutorials) and `reference-docs/` (140 GraphQL schema references).

### Getting started and navigation tutorials (about 9 files)
Step-by-step guides for first queries against the API: setup, listing hubs and projects, and finding elements.
- [Before you begin](how-to-docs/before_you_begin.md): prerequisites and setup.
- [Get hubs](how-to-docs/tutorial01-gethubs.md)
- [Get projects](how-to-docs/tutorial01-getprojects.md)
- [Navigate elements](how-to-docs/tutorial01-nav-elements.md)
- [Elements by category](how-to-docs/tutorial01-elementsbycategory.md)

### Filtering and querying elements (about 7 files)
The `tutorial02` series covers filtering, property queries, and distinct values.
- [Distinct values query](how-to-docs/tutorial02-distinctvaluesquery.md)
- [Tutorial 2, task 1a](how-to-docs/tutorial02-task1a.md), with tasks 2a–6a following the same pattern (for example, [task 6a](how-to-docs/tutorial02-task6a.md)).

### Extending element data (about 6 files)
Custom property definitions, and adding, updating and removing extension properties on elements.
- [Create property definition](how-to-docs/extend_element_data-create_property_definition.md)
- [Custom property elements](how-to-docs/extend_element_data-custom_property_elements.md)
- [Category binding filter workflow](how-to-docs/extend_element_data-category_binding_filter_workflow.md)
- [Retrieve all elements](how-to-docs/extend_element_data-retrieve_all_elements.md)
- [Update cost property](how-to-docs/extend_element_data-update_cost_property.md)
- [Remove cost property](how-to-docs/extend_element_data-remove_cost_property.md)
- [Additional information](how-to-docs/extend_element_data-additional_information.md)

### Geometry, diff, and product-specific workflows (5 files)
- [Filter elements by origin](how-to-docs/geometry-filter-elements-by-origin.md)
- [Get axis and origin elements](how-to-docs/geometry-get-axis-origin-elements.md)
- [Diff API tutorial](how-to-docs/diff_api-diff_api_tutorial.md): compare element and element group versions.
- [Query Plant 3D data](how-to-docs/plant3d-query_plant3d_data.md)
- [Query Revit sync data](how-to-docs/revit_sync-query_sync_data.md)

### GraphQL endpoint and scalars (2 files)
- [GraphQL endpoint](reference-docs/graphqlendpoint.md)
- [Scalars](reference-docs/scalars.md)

### Queries (about 40 files)
Entry points of the GraphQL schema (`queries-*`).
- Navigation: [hubs](reference-docs/queries-hubs.md), [hub](reference-docs/queries-hub.md), [projects](reference-docs/queries-projects.md), [project](reference-docs/queries-project.md), [folder](reference-docs/queries-folder.md), [foldersByProject](reference-docs/queries-foldersbyproject.md), [foldersByFolder](reference-docs/queries-foldersbyfolder.md).
- Element groups: [elementGroupsByProject](reference-docs/queries-elementgroupsbyproject.md), [elementGroupsByHub](reference-docs/queries-elementgroupsbyhub.md), [elementGroupsByFolder](reference-docs/queries-elementgroupsbyfolder.md), [elementGroupAtTip](reference-docs/queries-elementgroupattip.md), [elementGroupByVersionNumber](reference-docs/queries-elementgroupbyversionnumber.md).
- Elements: [elementsByElementGroup](reference-docs/queries-elementsbyelementgroup.md), [elementsByElementGroupAtVersion](reference-docs/queries-elementsbyelementgroupatversion.md), [elementsByElementGroupParallel](reference-docs/queries-elementsbyelementgroupparallel.md), [elementsByProject](reference-docs/queries-elementsbyproject.md), [elementsByFolder](reference-docs/queries-elementsbyfolder.md), [elementsByHub](reference-docs/queries-elementsbyhub.md), [elementAtTip](reference-docs/queries-elementattip.md), [associatedElementsByElements](reference-docs/queries-associatedelementsbyelements.md).
- Properties: [distinctPropertyValuesInElementGroupById](reference-docs/queries-distinctpropertyvaluesinelementgroupbyid.md), [propertyDefinitionsByElementGroup](reference-docs/queries-propertydefinitionsbyelementgroup.md), [propertyDefinitionCollection](reference-docs/queries-propertydefinitioncollection.md), [propertyDefinitionCollectionsByHub](reference-docs/queries-propertydefinitioncollectionsbyhub.md), [propertyDefinitionSpecifications](reference-docs/queries-propertydefinitionspecifications.md).
- Geometry: [geometryDataByElement](reference-docs/queries-geometrydatabyelement.md), [geometryDataByElements](reference-docs/queries-geometrydatabyelements.md).
- Diff and extraction status: [diffElementByVersionWithLatest](reference-docs/queries-diffelementbyversionwithlatest.md), [diffElementGroupByVersionWithLatest](reference-docs/queries-diffelementgroupbyversionwithlatest.md), [elementGroupExtractionStatus](reference-docs/queries-elementgroupextractionstatus.md).

### Input types (about 29 files)
Filter, pagination and mutation inputs (`inputs-*`).
- Filters: [ElementFilterInput](reference-docs/inputs-elementfilterinput.md), [ElementGroupFilterInput](reference-docs/inputs-elementgroupfilterinput.md), [CategoryFilterInput](reference-docs/inputs-categoryfilterinput.md), [PropertyFilterInput](reference-docs/inputs-propertyfilterinput.md), [HubFilterInput](reference-docs/inputs-hubfilterinput.md), [ProjectFilterInput](reference-docs/inputs-projectfilterinput.md), [FolderFilterInput](reference-docs/inputs-folderfilterinput.md), [GeometryComponentsFilterInput](reference-docs/inputs-geometrycomponentsfilterinput.md), [OriginComponentFilterInput](reference-docs/inputs-origincomponentfilterinput.md).
- Pagination and comparison: [PaginationInput](reference-docs/inputs-paginationinput.md), [ValueComparatorInput](reference-docs/inputs-valuecomparatorinput.md).
- Property and extension mutations: [CreatePropertyDefinitionCollectionInHubInput](reference-docs/inputs-createpropertydefinitioncollectioninhubinput.md), [AddExtensionPropertiesInput](reference-docs/inputs-addextensionpropertiesinput.md), [UpdateExtensionPropertiesInput](reference-docs/inputs-updateextensionpropertiesinput.md), [RemoveExtensionPropertiesInput](reference-docs/inputs-removeextensionpropertiesinput.md).

### Core data objects (about 35 files)
Hierarchy, elements, and properties (`objects-*`).
- Hierarchy: [Hub](reference-docs/objects-hub.md), [Project](reference-docs/objects-project.md), [Folder](reference-docs/objects-folder.md), [ElementGroup](reference-docs/objects-elementgroup.md), [ElementGroupVersion](reference-docs/objects-elementgroupversion.md), [Element](reference-docs/objects-element.md), [User](reference-docs/objects-user.md), plus paginated list types such as [Hubs](reference-docs/objects-hubs.md) and [Elements](reference-docs/objects-elements.md).
- Components: [ECSComponents](reference-docs/objects-ecscomponents.md), [IdentityComponent](reference-docs/objects-identitycomponent.md), [PropertiesComponent](reference-docs/objects-propertiescomponent.md), [ReferencesComponent](reference-docs/objects-referencescomponent.md), [ExtensionComponent](reference-docs/objects-extensioncomponent.md), [OriginComponent](reference-docs/objects-origincomponent.md), [RevisionComponent](reference-docs/objects-revisioncomponent.md).
- Properties: [Property](reference-docs/objects-property.md), [PropertyDefinition](reference-docs/objects-propertydefinition.md), [PropertyDefinitionCollection](reference-docs/objects-propertydefinitioncollection.md), [ReferenceProperty](reference-docs/objects-referenceproperty.md), [DistinctPropertyValues](reference-docs/objects-distinctpropertyvalues.md).
- Mutation payloads (4 files): [AddExtensionPropertiesPayload](reference-docs/objects-addextensionpropertiespayload.md), [CreatePropertyDefinitionCollectionInHubPayload](reference-docs/objects-createpropertydefinitioncollectioninhubpayload.md).
- Other: [Pagination](reference-docs/objects-pagination.md), [ExtractionStatus](reference-docs/objects-extractionstatus.md), [DownloadInfo](reference-docs/objects-downloadinfo.md).

### Geometry objects (about 20 files)
Geometry data and primitives.
- [GeometryDataOutput](reference-docs/objects-geometrydataoutput.md), [GeometryDataResponse](reference-docs/objects-geometrydataresponse.md), [GeometryRepresentationData](reference-docs/objects-geometryrepresentationdata.md), [GeometryPiece](reference-docs/objects-geometrypiece.md), [GeometryInstance](reference-docs/objects-geometryinstance.md), [GeometryPrimitive](reference-docs/objects-geometryprimitive.md).
- Components: [AxisRepresentationComponent](reference-docs/objects-axisrepresentationcomponent.md), [BodyRepresentationComponent](reference-docs/objects-bodyrepresentationcomponent.md).
- Primitives: [Point](reference-docs/objects-point.md), [Vector](reference-docs/objects-vector.md), [Line](reference-docs/objects-line.md), [Circle](reference-docs/objects-circle.md), [Ellipse](reference-docs/objects-ellipse.md), [BCurve](reference-docs/objects-bcurve.md), [Polyline](reference-docs/objects-polyline.md), [Transform](reference-docs/objects-transform.md), [BinaryData](reference-docs/objects-binarydata.md).

### Diff and version-history objects (about 10 files)
Types for comparing versions.
- [ElementDifference](reference-docs/objects-elementdifference.md), [ElementGroupDifference](reference-docs/objects-elementgroupdifference.md), [PropertyDifference](reference-docs/objects-propertydifference.md), [ComponentDifferences](reference-docs/objects-componentdifferences.md), [DifferenceType](reference-docs/objects-differencetype.md).
- [ElementGroupVersionHistory](reference-docs/objects-elementgroupversionhistory.md), [ElementGroupVersions](reference-docs/objects-elementgroupversions.md), [VersionTypeEnum](reference-docs/objects-versiontypeenum.md).
<!-- GENERATED:CONTENT_SUMMARY:END -->
