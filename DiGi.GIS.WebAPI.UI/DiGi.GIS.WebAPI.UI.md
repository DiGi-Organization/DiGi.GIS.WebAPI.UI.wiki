#### [DiGi\.GIS\.WebAPI\.UI](DiGi.GIS.WebAPI.UI.Overview.md 'DiGi\.GIS\.WebAPI\.UI\.Overview')

## DiGi\.GIS\.WebAPI\.UI Namespace
### Classes

<a name='DiGi.GIS.WebAPI.UI.Convert'></a>

## Convert Class

```csharp
public static class Convert
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Convert
### Methods

<a name='DiGi.GIS.WebAPI.UI.Convert.ToCommunication(thisDiGi.Analytical.Building.Classes.BuildingModel,double)'></a>

## Convert\.ToCommunication\(this BuildingModel, double\) Method

Converts the specified [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel') into a list of [DiGi\.Communication\.Classes\.ScatteringObject](https://learn.microsoft.com/en-us/dotnet/api/digi.communication.classes.scatteringobject 'DiGi\.Communication\.Classes\.ScatteringObject') instances \(one per building component\) by gathering and triangulating the surface of each component\.

```csharp
public static System.Collections.Generic.List<DiGi.Communication.Classes.ScatteringObject>? ToCommunication(this DiGi.Analytical.Building.Classes.BuildingModel? buidlingModel, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Convert.ToCommunication(thisDiGi.Analytical.Building.Classes.BuildingModel,double).buidlingModel'></a>

`buidlingModel` [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')

The [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel') to be converted\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Convert.ToCommunication(thisDiGi.Analytical.Building.Classes.BuildingModel,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used during triangulation\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[DiGi\.Communication\.Classes\.ScatteringObject](https://learn.microsoft.com/en-us/dotnet/api/digi.communication.classes.scatteringobject 'DiGi\.Communication\.Classes\.ScatteringObject')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
A list of [DiGi\.Communication\.Classes\.ScatteringObject](https://learn.microsoft.com/en-us/dotnet/api/digi.communication.classes.scatteringobject 'DiGi\.Communication\.Classes\.ScatteringObject') instances \(one per component\), or null if the building model or its components are null\.

<a name='DiGi.GIS.WebAPI.UI.Convert.ToDiGi_Building2DCentroidViewModels(string)'></a>

## Convert\.ToDiGi\_Building2DCentroidViewModels\(string\) Method

Reads the compact, columnar answer of the GIS Web API's `gis/building2D/centroidsbyadministrativeareal2Did` \(DiGi\.GIS\.WebAPI\#40\) \- `{"References":[…],"CountyIds":[…],"X":[…],"Y":[…]}`, the i\-th entry of every array describing one building \- straight into the view models the Typology area view draws its dots from\.

Parsed with [System\.Text\.Json\.JsonDocument](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsondocument 'System\.Text\.Json\.JsonDocument'), with no DiGi object in between: the full answer made the relay rebuild every row as a `Building2DCentroid` through `Core.Convert.ToDiGi` only to keep these four values, 155 307 times for county 1465 (DiGi.GIS.WebAPI.UI#29).

A body that is not that shape - not JSON, an array missing, arrays of unequal length, an entry of the wrong kind - is refused as a whole rather than read in part: a partial read would draw an area with buildings silently missing.

```csharp
public static System.Collections.Generic.List<DiGi.GIS.WebAPI.UI.ViewModels.Building2DCentroidViewModel>? ToDiGi_Building2DCentroidViewModels(string? json);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Convert.ToDiGi_Building2DCentroidViewModels(string).json'></a>

`json` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The response body\. This value can be null\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[Building2DCentroidViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.Building2DCentroidViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.Building2DCentroidViewModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
The centroids in body order, an empty list for four empty arrays, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the body is missing or not the compact shape\.

<a name='DiGi.GIS.WebAPI.UI.Create'></a>

## Create Class

```csharp
public static class Create
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Create
### Methods

<a name='DiGi.GIS.WebAPI.UI.Create.GLTFSceneViewModel(thisDiGi.GLTF.Classes.GLTFScene,string)'></a>

## Create\.GLTFSceneViewModel\(this GLTFScene, string\) Method

Creates a [GLTFSceneViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.GLTFSceneViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.GLTFSceneViewModel') for the 3D viewer from the specified [DiGi\.GLTF\.Classes\.GLTFScene](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfscene 'DiGi\.GLTF\.Classes\.GLTFScene') by serializing the scene to JSON and exporting it as a base64 encoded binary glTF \(\.glb\) payload\.

```csharp
public static DiGi.GIS.WebAPI.UI.ViewModels.GLTFSceneViewModel? GLTFSceneViewModel(this DiGi.GLTF.Classes.GLTFScene? gLTFScene, string? title=null);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.GLTFSceneViewModel(thisDiGi.GLTF.Classes.GLTFScene,string).gLTFScene'></a>

`gLTFScene` [DiGi\.GLTF\.Classes\.GLTFScene](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfscene 'DiGi\.GLTF\.Classes\.GLTFScene')

The [DiGi\.GLTF\.Classes\.GLTFScene](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfscene 'DiGi\.GLTF\.Classes\.GLTFScene') to be rendered\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.GLTFSceneViewModel(thisDiGi.GLTF.Classes.GLTFScene,string).title'></a>

`title` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The title displayed above the viewer\. If this value is null, the scene name is used\.

#### Returns
[GLTFSceneViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.GLTFSceneViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.GLTFSceneViewModel')  
A [GLTFSceneViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.GLTFSceneViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.GLTFSceneViewModel') ready to be passed to the glTF scene view, or null if the scene is null or could not be exported\.

<a name='DiGi.GIS.WebAPI.UI.Create.Polygon2D(thisDiGi.Geometry.Planar.Classes.BoundingBox2D)'></a>

## Create\.Polygon2D\(this BoundingBox2D\) Method

Creates a 4\-corner rectangular [DiGi\.Geometry\.Planar\.Classes\.Polygon2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygon2d 'DiGi\.Geometry\.Planar\.Classes\.Polygon2D') from the specified [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')\.

```csharp
public static DiGi.Geometry.Planar.Classes.Polygon2D? Polygon2D(this DiGi.Geometry.Planar.Classes.BoundingBox2D? boundingBox2D);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.Polygon2D(thisDiGi.Geometry.Planar.Classes.BoundingBox2D).boundingBox2D'></a>

`boundingBox2D` [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')

The 2D bounding box to convert\. This value can be null\.

#### Returns
[DiGi\.Geometry\.Planar\.Classes\.Polygon2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygon2d 'DiGi\.Geometry\.Planar\.Classes\.Polygon2D')  
A [DiGi\.Geometry\.Planar\.Classes\.Polygon2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygon2d 'DiGi\.Geometry\.Planar\.Classes\.Polygon2D') representing the bounding box rectangle, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if the bounding box is null or invalid\.

<a name='DiGi.GIS.WebAPI.UI.Create.Polygon2D(thisDiGi.Geometry.Planar.Classes.Circle2D,int)'></a>

## Create\.Polygon2D\(this Circle2D, int\) Method

Creates a closed [DiGi\.Geometry\.Planar\.Classes\.Polygon2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygon2d 'DiGi\.Geometry\.Planar\.Classes\.Polygon2D') approximating the specified [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D') with the given number of segments\.

```csharp
public static DiGi.Geometry.Planar.Classes.Polygon2D? Polygon2D(this DiGi.Geometry.Planar.Classes.Circle2D? circle2D, int segmentCount=64);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.Polygon2D(thisDiGi.Geometry.Planar.Classes.Circle2D,int).circle2D'></a>

`circle2D` [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')

The circle to discretize\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.Polygon2D(thisDiGi.Geometry.Planar.Classes.Circle2D,int).segmentCount'></a>

`segmentCount` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of segments to divide the circle perimeter into\. Defaults to [TerrainCircleSegmentCount](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.TerrainCircleSegmentCount 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.TerrainCircleSegmentCount')\.

#### Returns
[DiGi\.Geometry\.Planar\.Classes\.Polygon2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygon2d 'DiGi\.Geometry\.Planar\.Classes\.Polygon2D')  
A [DiGi\.Geometry\.Planar\.Classes\.Polygon2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygon2d 'DiGi\.Geometry\.Planar\.Classes\.Polygon2D') representing the discretized circle, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if the circle is null or invalid\.

<a name='DiGi.GIS.WebAPI.UI.Create.SolarGLTFNodes(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,System.Collections.Generic.IEnumerable_DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult_,DiGi.Core.Interfaces.IReference,double)'></a>

## Create\.SolarGLTFNodes\(this BuildingModel, IEnumerable\<BuildingModel\>, IEnumerable\<SurfaceSolarRadiationResult\>, IReference, double\) Method

Builds the glTF nodes of the solar radiation viewer from already calculated results: the analysed building component by component, each receiving surface coloured by its annual irradiation \([SolarIrradiationColor\(double\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.SolarIrradiationColor(double) 'DiGi\.GIS\.WebAPI\.UI\.Query\.SolarIrradiationColor\(double\)')\) and carrying its [SurfaceSolarRadiationResult](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SurfaceSolarRadiationResult') as the node properties, every other component neutral grey, and the neighbours as grey semi\-transparent envelopes for context\.

It takes results rather than solving, so a stored calculation can be displayed again without a new solve. No terrain is added: the solve ignores it.

```csharp
public static System.Collections.Generic.List<DiGi.GLTF.Classes.GLTFNode>? SolarGLTFNodes(this DiGi.Analytical.Building.Classes.BuildingModel? buildingModel, System.Collections.Generic.IEnumerable<DiGi.Analytical.Building.Classes.BuildingModel>? buildingModels_Surrounding, System.Collections.Generic.IEnumerable<DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult>? surfaceSolarRadiationResults, DiGi.Core.Interfaces.IReference? reference, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.SolarGLTFNodes(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,System.Collections.Generic.IEnumerable_DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult_,DiGi.Core.Interfaces.IReference,double).buildingModel'></a>

`buildingModel` [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')

The analysed building model\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.SolarGLTFNodes(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,System.Collections.Generic.IEnumerable_DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult_,DiGi.Core.Interfaces.IReference,double).buildingModels_Surrounding'></a>

`buildingModels_Surrounding` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The neighbouring building models shown for context, or null for none\. A copy of [buildingModel](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.SolarGLTFNodes(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,System.Collections.Generic.IEnumerable_DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult_,DiGi.Core.Interfaces.IReference,double).buildingModel 'DiGi\.GIS\.WebAPI\.UI\.Create\.SolarGLTFNodes\(this DiGi\.Analytical\.Building\.Classes\.BuildingModel, System\.Collections\.Generic\.IEnumerable\<DiGi\.Analytical\.Building\.Classes\.BuildingModel\>, System\.Collections\.Generic\.IEnumerable\<DiGi\.GIS\.WebAPI\.UI\.Classes\.SurfaceSolarRadiationResult\>, DiGi\.Core\.Interfaces\.IReference, double\)\.buildingModel') among them is skipped\.

<a name='DiGi.GIS.WebAPI.UI.Create.SolarGLTFNodes(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,System.Collections.Generic.IEnumerable_DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult_,DiGi.Core.Interfaces.IReference,double).surfaceSolarRadiationResults'></a>

`surfaceSolarRadiationResults` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[SurfaceSolarRadiationResult](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SurfaceSolarRadiationResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The results of the receiving surfaces, matched to the components by [Reference](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult.Reference 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SurfaceSolarRadiationResult\.Reference')\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.SolarGLTFNodes(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,System.Collections.Generic.IEnumerable_DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult_,DiGi.Core.Interfaces.IReference,double).reference'></a>

`reference` [DiGi\.Core\.Interfaces\.IReference](https://learn.microsoft.com/en-us/dotnet/api/digi.core.interfaces.ireference 'DiGi\.Core\.Interfaces\.IReference')

The optional root reference of the building model \(a county \+ building [DiGi\.Core\.Classes\.ComplexReference](https://learn.microsoft.com/en-us/dotnet/api/digi.core.classes.complexreference 'DiGi\.Core\.Classes\.ComplexReference'), as the 3D building viewer uses\); each component node extends it by the component's step\.

<a name='DiGi.GIS.WebAPI.UI.Create.SolarGLTFNodes(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,System.Collections.Generic.IEnumerable_DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult_,DiGi.Core.Interfaces.IReference,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used by the triangulation\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
The nodes in world coordinates, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the building model is null or has no convertible component\.

<a name='DiGi.GIS.WebAPI.UI.Create.SolarJobViewModel(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid)'></a>

## Create\.SolarJobViewModel\(this SolarJobQueue, Guid\) Method

Creates the view of a background solar radiation job, read in one step under the lock of its queue so that its state, times and place agree with each other\.

```csharp
public static DiGi.GIS.WebAPI.UI.ViewModels.SolarJobViewModel? SolarJobViewModel(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue, System.Guid id);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.SolarJobViewModel(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue of jobs\.

<a name='DiGi.GIS.WebAPI.UI.Create.SolarJobViewModel(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The unique identifier of the job\.

#### Returns
[SolarJobViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.SolarJobViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.SolarJobViewModel')  
The view of the job, or null when it is unknown or has expired\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions)'></a>

## Create\.SurfaceSolarRadiationResults\(this BuildingModel, IEnumerable\<BuildingModel\>, EPWFile, ShadingSolverOptions\) Method

Calculates the annual solar radiation on the external walls and roofs of a building, shaded by the building itself and by its neighbours, over one EPW year\.

Composes [SolarReceiverNormals\(this BuildingModel\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.SolarReceiverNormals(thisDiGi.Analytical.Building.Classes.BuildingModel) 'DiGi\.GIS\.WebAPI\.UI\.Query\.SolarReceiverNormals\(this DiGi\.Analytical\.Building\.Classes\.BuildingModel\)'), `ToSolar` (the external walls and roofs receive, everything else - the building's other components and every neighbour - only casts shade) and [SurfaceSolarRadiationResults\(this ShadingModel, IDictionary&lt;string,Vector3D&gt;, EPWFile, ShadingSolverOptions, Action&lt;string&gt;\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_) 'DiGi\.GIS\.WebAPI\.UI\.Create\.SurfaceSolarRadiationResults\(this DiGi\.Solar\.Classes\.ShadingModel, System\.Collections\.Generic\.IDictionary\<string,DiGi\.Geometry\.Spatial\.Classes\.Vector3D\>, DiGi\.EPW\.Classes\.EPWFile, DiGi\.Solar\.Classes\.ShadingSolverOptions, System\.Action\<string\>\)'). A caller that has to refuse a request between those steps (a receiver or caster limit) calls them itself.

```csharp
public static System.Collections.Generic.List<DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult>? SurfaceSolarRadiationResults(this DiGi.Analytical.Building.Classes.BuildingModel? buildingModel, System.Collections.Generic.IEnumerable<DiGi.Analytical.Building.Classes.BuildingModel>? buildingModels_Surrounding, DiGi.EPW.Classes.EPWFile? ePWFile, DiGi.Solar.Classes.ShadingSolverOptions? shadingSolverOptions);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions).buildingModel'></a>

`buildingModel` [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')

The analysed building model, already stamped with its coordinates and time zone \(`GIS.Analytical.Modify.UpdateBuildingInformation`\)\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions).buildingModels_Surrounding'></a>

`buildingModels_Surrounding` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The neighbouring building models casting shade, or null for none\. A copy of [buildingModel](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions).buildingModel 'DiGi\.GIS\.WebAPI\.UI\.Create\.SurfaceSolarRadiationResults\(this DiGi\.Analytical\.Building\.Classes\.BuildingModel, System\.Collections\.Generic\.IEnumerable\<DiGi\.Analytical\.Building\.Classes\.BuildingModel\>, DiGi\.EPW\.Classes\.EPWFile, DiGi\.Solar\.Classes\.ShadingSolverOptions\)\.buildingModel') among them is skipped\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions).ePWFile'></a>

`ePWFile` [DiGi\.EPW\.Classes\.EPWFile](https://learn.microsoft.com/en-us/dotnet/api/digi.epw.classes.epwfile 'DiGi\.EPW\.Classes\.EPWFile')

The EPW weather file\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Analytical.Building.Classes.BuildingModel,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions).shadingSolverOptions'></a>

`shadingSolverOptions` [DiGi\.Solar\.Classes\.ShadingSolverOptions](https://learn.microsoft.com/en-us/dotnet/api/digi.solar.classes.shadingsolveroptions 'DiGi\.Solar\.Classes\.ShadingSolverOptions')

The solver options; its time series is replaced by the EPW hours\. Null uses the defaults\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[SurfaceSolarRadiationResult](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SurfaceSolarRadiationResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
One result per receiving surface, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the model is null or unstamped \(no coordinates\), has no external envelope, or the EPW file has no usable hour\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_)'></a>

## Create\.SurfaceSolarRadiationResults\(this ShadingModel, IDictionary\<string,Vector3D\>, EPWFile, ShadingSolverOptions, Action\<string\>\) Method

Solves a shading model over the hours of one EPW year and integrates the irradiation of each receiving surface\.

Every EPW hour with global, direct and diffuse radiation is sampled at its mid-hour instant in the reference year ([SolarReferenceDateTime\(this DateTime\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.SolarReferenceDateTime(thisSystem.DateTime) 'DiGi\.GIS\.WebAPI\.UI\.Query\.SolarReferenceDateTime\(this System\.DateTime\)')). The shading model is solved for those instants with [DiGi\.Solar\.Classes\.ShadingSolver](https://learn.microsoft.com/en-us/dotnet/api/digi.solar.classes.shadingsolver 'DiGi\.Solar\.Classes\.ShadingSolver'), which writes its results into [shadingModel](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_).shadingModel 'DiGi\.GIS\.WebAPI\.UI\.Create\.SurfaceSolarRadiationResults\(this DiGi\.Solar\.Classes\.ShadingModel, System\.Collections\.Generic\.IDictionary\<string,DiGi\.Geometry\.Spatial\.Classes\.Vector3D\>, DiGi\.EPW\.Classes\.EPWFile, DiGi\.Solar\.Classes\.ShadingSolverOptions, System\.Action\<string\>\)\.shadingModel'). For each receiver and hour, the irradiance of the surface is `Solar.Create.IrradianceResult` on its outward normal, and the power is `Solar.Create.SolarPowerResult_ByShadingFactor` with the solved shading factor: the shadow blocks the beam component. The sky diffuse and ground-reflected components are scaled by the unblocked share of the surface's sky and ground (`Solar.Create.ViewFactorResults`, the same projection over fixed hemisphere patches), so a wall covered by a neighbour loses them too. An open-sky twin with factor 0 and nothing blocking the view gives [IrradiationUnshaded](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult.IrradiationUnshaded 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SurfaceSolarRadiationResult\.IrradiationUnshaded').

A blocked part of the sky or ground contributes nothing: light reflected by the neighbouring facades and roofs is ignored, which underestimates surfaces in narrow street canyons and courtyards (DiGi-Organization/DiGi.Solar#15).

Each receiver's shading factors are read out once, without cloning the stored results, by `ShadingModel.TryGetShadingFactors` (DiGi-Organization/DiGi.Solar#13, DiGi.GIS.WebAPI.UI#63); a stored result with a NaN area has no factor, so its hour is skipped. `ShadingModel.TryGetShadingFactor` would fetch and scan all of them on every call, 9–75 ms per call on the web UI host (DiGi.GIS.WebAPI.UI#59, comment 5830021444). The sun direction and the albedo depend only on the hour and are computed once per hour.

Snow cover is never assumed: the served EPW files carry either filler snow depth (IWEC WARSAW reports snow for 8 322 hours) or no albedo at all, so the albedo is the file's own value or the 0.2 default.

A receiver without an outward normal in [normals](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_).normals 'DiGi\.GIS\.WebAPI\.UI\.Create\.SurfaceSolarRadiationResults\(this DiGi\.Solar\.Classes\.ShadingModel, System\.Collections\.Generic\.IDictionary\<string,DiGi\.Geometry\.Spatial\.Classes\.Vector3D\>, DiGi\.EPW\.Classes\.EPWFile, DiGi\.Solar\.Classes\.ShadingSolverOptions, System\.Action\<string\>\)\.normals'), with no area, or that the solver could not assign (no plane or no triangulation) gets no result. A daytime hour missing from a receiver's results is skipped.

```csharp
public static System.Collections.Generic.List<DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult>? SurfaceSolarRadiationResults(this DiGi.Solar.Classes.ShadingModel? shadingModel, System.Collections.Generic.IDictionary<string,DiGi.Geometry.Spatial.Classes.Vector3D>? normals, DiGi.EPW.Classes.EPWFile? ePWFile, DiGi.Solar.Classes.ShadingSolverOptions? shadingSolverOptions, System.Action<string>? log=null);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_).shadingModel'></a>

`shadingModel` [DiGi\.Solar\.Classes\.ShadingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.solar.classes.shadingmodel 'DiGi\.Solar\.Classes\.ShadingModel')

The shading model: the receivers and shading\-only casters, with coordinates and a time zone\. It receives the solver results\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_).normals'></a>

`normals` [System\.Collections\.Generic\.IDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')[DiGi\.Geometry\.Spatial\.Classes\.Vector3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.vector3d 'DiGi\.Geometry\.Spatial\.Classes\.Vector3D')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')

The outward unit normal of each receiver, keyed by its reference \([SolarReceiverNormals\(this BuildingModel\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.SolarReceiverNormals(thisDiGi.Analytical.Building.Classes.BuildingModel) 'DiGi\.GIS\.WebAPI\.UI\.Query\.SolarReceiverNormals\(this DiGi\.Analytical\.Building\.Classes\.BuildingModel\)')\)\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_).ePWFile'></a>

`ePWFile` [DiGi\.EPW\.Classes\.EPWFile](https://learn.microsoft.com/en-us/dotnet/api/digi.epw.classes.epwfile 'DiGi\.EPW\.Classes\.EPWFile')

The EPW weather file\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_).shadingSolverOptions'></a>

`shadingSolverOptions` [DiGi\.Solar\.Classes\.ShadingSolverOptions](https://learn.microsoft.com/en-us/dotnet/api/digi.solar.classes.shadingsolveroptions 'DiGi\.Solar\.Classes\.ShadingSolverOptions')

The solver options; a copy is solved with its time series replaced by the EPW hours, so the caller's instance is left untouched\. Null uses the defaults\.

<a name='DiGi.GIS.WebAPI.UI.Create.SurfaceSolarRadiationResults(thisDiGi.Solar.Classes.ShadingModel,System.Collections.Generic.IDictionary_string,DiGi.Geometry.Spatial.Classes.Vector3D_,DiGi.EPW.Classes.EPWFile,DiGi.Solar.Classes.ShadingSolverOptions,System.Action_string_).log'></a>

`log` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

Receives one line with the direction groups and the solve, view factor and aggregation times, or null for none\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[SurfaceSolarRadiationResult](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SurfaceSolarRadiationResult 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SurfaceSolarRadiationResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
One result per receiving surface, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when an input is null, the model has no coordinates, the EPW file has no usable hour, or the solver fails\.

<a name='DiGi.GIS.WebAPI.UI.Create.Table(string)'></a>

## Create\.Table\(string\) Method

Creates the building data table one page of `POST /gis/BuildingData/tablebybuildingdatabypagingparameter` answers, from its wire JSON\.

The page is parsed with the [DiGi\.Core\.IO\.Table\.Classes\.TableConverter&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.tableconverter-3 'DiGi\.Core\.IO\.Table\.Classes\.TableConverter\`3') the deployed GIS Web API's own `Create.Table` uses: the columns resolve through their `_type` discriminator into the solver's [DiGi\.Core\.IO\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.column 'DiGi\.Core\.IO\.Table\.Classes\.Column') (they arrive as `ExtendedColumn`, a [DiGi\.Core\.IO\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.column 'DiGi\.Core\.IO\.Table\.Classes\.Column')), and every cell is converted to the column's declared type. Parsing the table any other way - for instance into `DiGi.PostgreSQL.Table.Classes.Table`, whose `Column` is an unrelated class - deserializes the rows but silently drops every column.

```csharp
public static DiGi.Core.IO.Table.Classes.Table? Table(string? json);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.Table(string).json'></a>

`json` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The wire JSON of the page\. This value can be null, in which case null is returned\.

#### Returns
[DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')  
The page as the solver's table, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the input is null or not a table\.

<a name='DiGi.GIS.WebAPI.UI.Create.TableAsync(System.IO.Stream,System.Threading.CancellationToken)'></a>

## Create\.TableAsync\(Stream, CancellationToken\) Method

Asynchronously creates the building data table one page of `POST /gis/BuildingData/tablebybuildingdatabypagingparameter` answers, read straight from the response stream\.

The variant the page fetch uses: a 10 000-row page is 600 KB of JSON, and reading it into a string first only doubles the bytes held before the same converter parses them. Same converter, same options and same result as [Table\(string\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.Table(string) 'DiGi\.GIS\.WebAPI\.UI\.Create\.Table\(string\)').

```csharp
public static System.Threading.Tasks.Task<DiGi.Core.IO.Table.Classes.Table?> TableAsync(System.IO.Stream? stream, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TableAsync(System.IO.Stream,System.Threading.CancellationToken).stream'></a>

`stream` [System\.IO\.Stream](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream 'System\.IO\.Stream')

The response stream of the page\. This value can be null, in which case null is returned\.

<a name='DiGi.GIS.WebAPI.UI.Create.TableAsync(System.IO.Stream,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The page as the solver's table, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the input is null or not a table\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.BoundingBox2D,double,double)'></a>

## Create\.TerrainGLTFNode\(this GLTFNode, IEnumerable\<BuildingModel\>, BoundingBox2D, double, double\) Method

Creates the [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode') holding the ground surface of a scene with a regular rectangular boundary applied and the outlines of the given buildings cut out of it\.

```csharp
public static DiGi.GLTF.Classes.GLTFNode? TerrainGLTFNode(this DiGi.GLTF.Classes.GLTFNode? gLTFNode, System.Collections.Generic.IEnumerable<DiGi.Analytical.Building.Classes.BuildingModel>? buildingModels, DiGi.Geometry.Planar.Classes.BoundingBox2D? boundaryBoundingBox, double offset=0.05, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).gLTFNode'></a>

`gLTFNode` [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')

The node holding the ground surface\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).buildingModels'></a>

`buildingModels` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The buildings standing on the surface\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).boundaryBoundingBox'></a>

`boundaryBoundingBox` [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')

The rectangular bounding box to clip the ground surface to\. When null, no boundary clipping is performed\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).offset'></a>

`offset` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The outward offset distance in meters applied to the building footprints before cutting the terrain\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used for the outlines and for the subtraction\.

#### Returns
[DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')  
A new node holding the clipped surface with building footprints cut out, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if no surface remains\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double)'></a>

## Create\.TerrainGLTFNode\(this GLTFNode, IEnumerable\<BuildingModel\>, Circle2D, double, double\) Method

Creates the [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode') holding the ground surface of a scene with a regular circular boundary applied and the outlines of the given buildings cut out of it\.

```csharp
public static DiGi.GLTF.Classes.GLTFNode? TerrainGLTFNode(this DiGi.GLTF.Classes.GLTFNode? gLTFNode, System.Collections.Generic.IEnumerable<DiGi.Analytical.Building.Classes.BuildingModel>? buildingModels, DiGi.Geometry.Planar.Classes.Circle2D? boundaryCircle, double offset=0.05, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).gLTFNode'></a>

`gLTFNode` [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')

The node holding the ground surface\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).buildingModels'></a>

`buildingModels` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The buildings standing on the surface\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).boundaryCircle'></a>

`boundaryCircle` [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')

The circular boundary to clip the ground surface to\. When null, no boundary clipping is performed\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).offset'></a>

`offset` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The outward offset distance in meters applied to the building footprints before cutting the terrain\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used for the outlines and for the subtraction\.

#### Returns
[DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')  
A new node holding the clipped surface with building footprints cut out, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if no surface remains\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,double,double)'></a>

## Create\.TerrainGLTFNode\(this GLTFNode, IEnumerable\<BuildingModel\>, double, double\) Method

Creates the [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode') holding the ground surface of a scene with the outlines of the given buildings cut out of it\.

The surface and the buildings both carry real elevations, so an uncut surface runs straight through the ground floors and basements standing on it. Cutting the outline of every building out of it leaves the interiors clear and the ground meeting the walls from outside.

A small outward offset can be applied to expand the cut opening beyond the building footprint to prevent visual z-fighting or ground clipping against the wall base.

```csharp
public static DiGi.GLTF.Classes.GLTFNode? TerrainGLTFNode(this DiGi.GLTF.Classes.GLTFNode? gLTFNode, System.Collections.Generic.IEnumerable<DiGi.Analytical.Building.Classes.BuildingModel>? buildingModels, double offset=0.05, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,double,double).gLTFNode'></a>

`gLTFNode` [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')

The node holding the ground surface, as created by [TerrainGLTFNodeAsync\(this HttpClient, string, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,string,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Create\.TerrainGLTFNodeAsync\(this System\.Net\.Http\.HttpClient, string, string, System\.Threading\.CancellationToken\)')\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,double,double).buildingModels'></a>

`buildingModels` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The buildings standing on the surface\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,double,double).offset'></a>

`offset` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The outward offset distance in meters applied to the building footprints before cutting the terrain\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNode(thisDiGi.GLTF.Classes.GLTFNode,System.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,double,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used for the outlines and for the subtraction\.

#### Returns
[DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')  
A new node holding the surface with the buildings cut out, the given node when there is nothing to cut, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the buildings cover the whole surface\.

### Remarks
The node is returned untouched whenever there is nothing to cut \- no node, no surface, or no building covering any ground \- so a caller can apply this to whatever the terrain service answered without checking first\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.BoundingBox2D,string,System.Nullable_double_,double,System.Threading.CancellationToken)'></a>

## Create\.TerrainGLTFNodeAsync\(this HttpClient, BoundingBox2D, string, Nullable\<double\>, double, CancellationToken\) Method

Asynchronously creates the [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode') holding the ground surface of a rectangular bounding box, read from the GIS Web API terrain service and clipped to a regular rectangular boundary\.

```csharp
public static System.Threading.Tasks.Task<DiGi.GLTF.Classes.GLTFNode?> TerrainGLTFNodeAsync(this System.Net.Http.HttpClient? httpClient, DiGi.Geometry.Planar.Classes.BoundingBox2D? boundingBox2D, string? name=null, System.Nullable<double> tolerance=null, double buffer=15.0, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.BoundingBox2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.BoundingBox2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).boundingBox2D'></a>

`boundingBox2D` [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')

The area to show the terrain surface of, in PL\-1992 \(EPSG:2180\) metres\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.BoundingBox2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).name'></a>

`name` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The name given to the node\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.BoundingBox2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).tolerance'></a>

`tolerance` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

An optional tolerance for the spatial query, in metres\. When omitted the terrain service applies its own default\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.BoundingBox2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).buffer'></a>

`buffer` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The clip margin in metres added to the query beyond the display boundary\. The query is additionally grown by one worst case lattice diagonal \- see [TerrainQueryCircle\(this Circle2D, double, double, double\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainQueryCircle\(this DiGi\.Geometry\.Planar\.Classes\.Circle2D, double, double, double\)') \- so that the surface the service answers contains the display boundary before it is clipped\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.BoundingBox2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The terrain node with a regular rectangular boundary, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the area has no surface to show\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.Circle2D,string,System.Nullable_double_,double,System.Threading.CancellationToken)'></a>

## Create\.TerrainGLTFNodeAsync\(this HttpClient, Circle2D, string, Nullable\<double\>, double, CancellationToken\) Method

Asynchronously creates the [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode') holding the ground surface of a circular area, read from the GIS Web API terrain service and clipped to a regular circular boundary\.

```csharp
public static System.Threading.Tasks.Task<DiGi.GLTF.Classes.GLTFNode?> TerrainGLTFNodeAsync(this System.Net.Http.HttpClient? httpClient, DiGi.Geometry.Planar.Classes.Circle2D? circle2D, string? name=null, System.Nullable<double> tolerance=null, double buffer=15.0, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.Circle2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.Circle2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).circle2D'></a>

`circle2D` [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')

The area to show the terrain surface of, in PL\-1992 \(EPSG:2180\) metres\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.Circle2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).name'></a>

`name` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The name given to the node\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.Circle2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).tolerance'></a>

`tolerance` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

An optional tolerance for the spatial query, in metres\. When omitted the terrain service applies its own default\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.Circle2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).buffer'></a>

`buffer` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The clip margin in metres added to the query beyond the display boundary\. The query is additionally grown by one worst case lattice diagonal \- see [TerrainQueryCircle\(this Circle2D, double, double, double\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainQueryCircle\(this DiGi\.Geometry\.Planar\.Classes\.Circle2D, double, double, double\)') \- so that the surface the service answers contains the display boundary before it is clipped\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,DiGi.Geometry.Planar.Classes.Circle2D,string,System.Nullable_double_,double,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The terrain node with a regular circular boundary, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the area has no surface to show\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,string,string,System.Threading.CancellationToken)'></a>

## Create\.TerrainGLTFNodeAsync\(this HttpClient, string, string, CancellationToken\) Method

Asynchronously creates the [DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode') holding the ground surface of an area, read from the GIS Web API terrain service\.

The surface keeps the elevations it is stored with. Nothing is shifted onto another datum here, so a scene mixing terrain with other geometry only lines up when that geometry carries real elevations too - see the TERRAIN note on [TerrainEnabled](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.TerrainEnabled 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.TerrainEnabled').

[null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') is returned whenever there is no surface to show, for any reason (see [TerrainJsonAsync\(this HttpClient, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainJsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainJsonAsync\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)')). A caller adds the node when it gets one and carries on unchanged when it does not.

```csharp
public static System.Threading.Tasks.Task<DiGi.GLTF.Classes.GLTFNode?> TerrainGLTFNodeAsync(this System.Net.Http.HttpClient? httpClient, string? requestUri, string? name=null, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,string,string,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,string,string,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The terrain service URL to read the surface from, as built by [TerrainRequestUri\(this Circle2D, Nullable&lt;double&gt;\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.Circle2D,System.Nullable_double_) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainRequestUri\(this DiGi\.Geometry\.Planar\.Classes\.Circle2D, System\.Nullable\<double\>\)')\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,string,string,System.Threading.CancellationToken).name'></a>

`name` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The name given to the node\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TerrainGLTFNodeAsync(thisSystem.Net.Http.HttpClient,string,string,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.GLTF\.Classes\.GLTFNode](https://learn.microsoft.com/en-us/dotnet/api/digi.gltf.classes.gltfnode 'DiGi\.GLTF\.Classes\.GLTFNode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The terrain node, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the area has no surface to show\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyAppearance(thisDiGi.Core.Classes.Color)'></a>

## Create\.TypologyAppearance\(this Color\) Method

Creates the bucket appearance a Typology definition document carries for one color of the page\.

The page edits one color per bucket; the document needs an appearance per shape kind, so the color is written into a point, a face and a mesh appearance with [TypologyAppearanceThickness](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.TypologyAppearanceThickness 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.TypologyAppearanceThickness') on every kind - the point kind because the typology is displayed as points, and the face and mesh kinds for the viewers that render shapes. [Color\(this TypologyAppearance\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.Color(thisDiGi.Typology.Visual.Classes.TypologyAppearance) 'DiGi\.GIS\.WebAPI\.UI\.Query\.Color\(this DiGi\.Typology\.Visual\.Classes\.TypologyAppearance\)') reads the color back.

```csharp
public static DiGi.Typology.Visual.Classes.TypologyAppearance TypologyAppearance(this DiGi.Core.Classes.Color color);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyAppearance(thisDiGi.Core.Classes.Color).color'></a>

`color` [DiGi\.Core\.Classes\.Color](https://learn.microsoft.com/en-us/dotnet/api/digi.core.classes.color 'DiGi\.Core\.Classes\.Color')

The bucket color\.

#### Returns
[DiGi\.Typology\.Visual\.Classes\.TypologyAppearance](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.typologyappearance 'DiGi\.Typology\.Visual\.Classes\.TypologyAppearance')  
The appearance\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,DiGi.Core.IO.Table.Classes.Table)'></a>

## Create\.TypologyBuildingsViewModel\(this VisualTypology, Table\) Method

Flattens a solved [DiGi\.Typology\.Visual\.Classes\.VisualTypology](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualtypology 'DiGi\.Typology\.Visual\.Classes\.VisualTypology') tree into the view DTO, reading each building's county part and database identifier from the table the tree was solved over\.

The overload the solve action uses: the merged building data table carries the `Reference`, `County Id` and `Database Id` columns of every row (the first two the upstream projects whether asked for or not), so the two maps the other overload takes are read from it in one pass over its live rows and the caller keeps no bookkeeping of its own. A column the table does not carry leaves the corresponding value at 0 for every building.

```csharp
public static DiGi.GIS.WebAPI.UI.ViewModels.TypologyBuildingsViewModel? TypologyBuildingsViewModel(this DiGi.Typology.Visual.Classes.VisualTypology? visualTypology, DiGi.Core.IO.Table.Classes.Table? table);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,DiGi.Core.IO.Table.Classes.Table).visualTypology'></a>

`visualTypology` [DiGi\.Typology\.Visual\.Classes\.VisualTypology](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualtypology 'DiGi\.Typology\.Visual\.Classes\.VisualTypology')

The solved typology tree\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,DiGi.Core.IO.Table.Classes.Table).table'></a>

`table` [DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')

The building data table the tree was solved over\. This value can be null, in which case no part or identifier is known\.

#### Returns
[TypologyBuildingsViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.TypologyBuildingsViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.TypologyBuildingsViewModel')  
The view DTO, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the tree is null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,System.Collections.Generic.Dictionary_string,int_,System.Collections.Generic.Dictionary_string,long_)'></a>

## Create\.TypologyBuildingsViewModel\(this VisualTypology, Dictionary\<string,int\>, Dictionary\<string,long\>\) Method

Flattens a solved [DiGi\.Typology\.Visual\.Classes\.VisualTypology](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualtypology 'DiGi\.Typology\.Visual\.Classes\.VisualTypology') tree into the view DTO the area view renders: the recursive node tree and the flat building list\.

The tree is walked depth-first, children before their parent. Each node carries its name, description, color (read from the [DiGi\.Typology\.Visual\.Classes\.VisualTypologyItem\.Appearance](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualtypologyitem.appearance 'DiGi\.Typology\.Visual\.Classes\.VisualTypologyItem\.Appearance') via [Color\(this TypologyAppearance\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.Color(thisDiGi.Typology.Visual.Classes.TypologyAppearance) 'DiGi\.GIS\.WebAPI\.UI\.Query\.Color\(this DiGi\.Typology\.Visual\.Classes\.TypologyAppearance\)')), the count of its reference set and its children. Every reference becomes one [TypologyBuildingViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.TypologyBuildingViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.TypologyBuildingViewModel') entry, filed under the <b>deepest</b> node that holds it: a leaf's references are its own, and a bucket's references that none of its children holds - the rows the solver dropped at the next level because their value resolved to no bucket there - are filed under the bucket itself. So a building the tree counts under a node is always listed under that node or one below it, and the map, the grid and the building card agree with the tree; the pie still charts what the children hold against the node's own count.

The siblings of every node come back sorted ascending by bucket value - a range by its Min, a unique value by the value itself, a multi-word string value by its whole text - read from the name the solver gives the node, and the building list is emitted in that same tree order, so the view renders the buckets in value order rather than in the solver's data-encounter order (issue #36).

The [countyId\_ByReference](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,System.Collections.Generic.Dictionary_string,int_,System.Collections.Generic.Dictionary_string,long_).countyId_ByReference 'DiGi\.GIS\.WebAPI\.UI\.Create\.TypologyBuildingsViewModel\(this DiGi\.Typology\.Visual\.Classes\.VisualTypology, System\.Collections\.Generic\.Dictionary\<string,int\>, System\.Collections\.Generic\.Dictionary\<string,long\>\)\.countyId\_ByReference') maps a building reference to the county part it was fetched from, so the flat entry carries the correct `CountyId`. When the map is null or a reference is absent from it, the entry's `CountyId` is 0 - the view treats that as "part unknown" and skips the centroid join for that building.

The [id\_ByReference](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,System.Collections.Generic.Dictionary_string,int_,System.Collections.Generic.Dictionary_string,long_).id_ByReference 'DiGi\.GIS\.WebAPI\.UI\.Create\.TypologyBuildingsViewModel\(this DiGi\.Typology\.Visual\.Classes\.VisualTypology, System\.Collections\.Generic\.Dictionary\<string,int\>, System\.Collections\.Generic\.Dictionary\<string,long\>\)\.id\_ByReference') maps a building reference to its database identifier, so the flat entry carries the `Id` the details and 3D viewer links address. When the map is null or a reference is absent from it, the entry's `Id` is 0 - the view treats that as "identifier unknown" and hides the links that need it.

```csharp
public static DiGi.GIS.WebAPI.UI.ViewModels.TypologyBuildingsViewModel? TypologyBuildingsViewModel(this DiGi.Typology.Visual.Classes.VisualTypology? visualTypology, System.Collections.Generic.Dictionary<string,int>? countyId_ByReference=null, System.Collections.Generic.Dictionary<string,long>? id_ByReference=null);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,System.Collections.Generic.Dictionary_string,int_,System.Collections.Generic.Dictionary_string,long_).visualTypology'></a>

`visualTypology` [DiGi\.Typology\.Visual\.Classes\.VisualTypology](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualtypology 'DiGi\.Typology\.Visual\.Classes\.VisualTypology')

The solved typology tree\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,System.Collections.Generic.Dictionary_string,int_,System.Collections.Generic.Dictionary_string,long_).countyId_ByReference'></a>

`countyId_ByReference` [System\.Collections\.Generic\.Dictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')

A map from building reference to the county part identifier it was fetched from, or null when the part is not tracked\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyBuildingsViewModel(thisDiGi.Typology.Visual.Classes.VisualTypology,System.Collections.Generic.Dictionary_string,int_,System.Collections.Generic.Dictionary_string,long_).id_ByReference'></a>

`id_ByReference` [System\.Collections\.Generic\.Dictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.Int64](https://learn.microsoft.com/en-us/dotnet/api/system.int64 'System\.Int64')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')

A map from building reference to its database identifier, or null when the identifier is not tracked\.

#### Returns
[TypologyBuildingsViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.TypologyBuildingsViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.TypologyBuildingsViewModel')  
The view DTO, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the input is null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyDefinitionParameter(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_)'></a>

## Create\.TypologyDefinitionParameter\(this VisualColumnTypologyFilter\<Column\>, IEnumerable\<Column\>\) Method

Creates the page state of the Typology definition page from a document: one level per link of the [DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualcolumntypologyfilter-1 'DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter\`1') chain, with the column described from the live catalog and the rule's colors rendered as the page holds them\.

The document is checked by [TypologyDefinitionErrors\(this VisualColumnTypologyFilter&lt;Column&gt;, IEnumerable&lt;Column&gt;\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TypologyDefinitionErrors\(this DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter\<DiGi\.Core\.IO\.Table\.Classes\.Column\>, System\.Collections\.Generic\.IEnumerable\<DiGi\.PostgreSQL\.Table\.Classes\.Column\>\)') first and nothing is built when it reports anything, so an import never replaces the page with a level it cannot show. Range rows come from the rule in ascending order with the color filed under the range; unique-value rows come from the collection keys, each converted back to the column's CLR type (`"null"` to the NULL bucket) so the page compares them with the values the unique-values endpoint lists. The inactive row list of a level is left empty rather than null, the shape `typology.js` keeps.

```csharp
public static DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter? TypologyDefinitionParameter(this DiGi.Typology.Visual.Classes.VisualColumnTypologyFilter<DiGi.Core.IO.Table.Classes.Column>? visualColumnTypologyFilter, System.Collections.Generic.IEnumerable<DiGi.PostgreSQL.Table.Classes.Column>? columns);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyDefinitionParameter(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).visualColumnTypologyFilter'></a>

`visualColumnTypologyFilter` [DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter&lt;](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualcolumntypologyfilter-1 'DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter\`1')[DiGi\.Core\.IO\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.column 'DiGi\.Core\.IO\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualcolumntypologyfilter-1 'DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter\`1')

The root of the document chain\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.TypologyDefinitionParameter(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).columns'></a>

`columns` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The live column catalog of the building data table\. This value can be null\.

#### Returns
[TypologyDefinitionParameter](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter 'DiGi\.GIS\.WebAPI\.UI\.Classes\.TypologyDefinitionParameter')  
The page state, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the document is invalid or the catalog is unavailable\.

<a name='DiGi.GIS.WebAPI.UI.Create.UserTokenCookieOptions()'></a>

## Create\.UserTokenCookieOptions\(\) Method

Creates the options this application writes and deletes its session token cookie with\.

`HttpOnly` puts the token out of reach of every script on the page: the browser presents it on each request, but nothing running in the page can read, copy or forward it. `Secure` keeps it off a plaintext connection - local development is served over https as well, so this holds there too.

`SameSite=Lax` means a cross-site POST does not carry the cookie, which is what lets the relay actions accept a request without an antiforgery token. Relaxing it to `None` without adding one would open them to cross-site forgery.

No expiry is set, so this is a session cookie. A token issued by the service lives one hour (`DiGi.User.WebAPI.Constants.Session.TokenLifetime`) and the signing key is regenerated whenever that host restarts, so a longer-lived cookie would only keep a dead token around to be refused.

A cookie is deleted by matching its name, path and domain, so the delete has to be given the same options as the append. That is why they are created here once rather than written out at each call site.

```csharp
public static Microsoft.AspNetCore.Http.CookieOptions UserTokenCookieOptions();
```

#### Returns
[Microsoft\.AspNetCore\.Http\.CookieOptions](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.cookieoptions 'Microsoft\.AspNetCore\.Http\.CookieOptions')  
The [Microsoft\.AspNetCore\.Http\.CookieOptions](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.cookieoptions 'Microsoft\.AspNetCore\.Http\.CookieOptions') used for the session token cookie\.

<a name='DiGi.GIS.WebAPI.UI.Create.VisualColumnTypologyFilter(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_)'></a>

## Create\.VisualColumnTypologyFilter\(this TypologyDefinitionParameter, IEnumerable\<Column\>\) Method

Creates the Typology definition document from the page state: the [DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualcolumntypologyfilter 'DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter') chain the page describes, one level per selected column\.

The state is checked by [TypologyDefinitionErrors\(this TypologyDefinitionParameter, IEnumerable&lt;Column&gt;\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TypologyDefinitionErrors\(this DiGi\.GIS\.WebAPI\.UI\.Classes\.TypologyDefinitionParameter, System\.Collections\.Generic\.IEnumerable\<DiGi\.PostgreSQL\.Table\.Classes\.Column\>\)') first and nothing is built when it reports anything, so the document never carries a partial level. Each level's column becomes a [DiGi\.Core\.IO\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.column 'DiGi\.Core\.IO\.Table\.Classes\.Column') carrying the catalog name, index and CLR type - the document identifies it by the slug of that name (`Core.IO.Query.UniqueId`), which is the catalog's `UniqueId`; the index is the catalog's projection index and is not trusted by any reader. Colors are filed through the rule's appearance collection indexer, so the `"[min, max]"` and value keys are rendered by `DiGi.Typology.Visual.Query.Key` and never spelled here; a unique value is converted to the column's CLR type before it is keyed, so `2010` bound as a JSON number files under the same key as the stored value.

```csharp
public static DiGi.Typology.Visual.Classes.VisualColumnTypologyFilter? VisualColumnTypologyFilter(this DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter? typologyDefinitionParameter, System.Collections.Generic.IEnumerable<DiGi.PostgreSQL.Table.Classes.Column>? columns);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Create.VisualColumnTypologyFilter(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).typologyDefinitionParameter'></a>

`typologyDefinitionParameter` [TypologyDefinitionParameter](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter 'DiGi\.GIS\.WebAPI\.UI\.Classes\.TypologyDefinitionParameter')

The page state\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Create.VisualColumnTypologyFilter(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).columns'></a>

`columns` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The live column catalog of the building data table\. This value can be null\.

#### Returns
[DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualcolumntypologyfilter 'DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter')  
The root of the chain, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the page state is invalid or the catalog is unavailable\.

<a name='DiGi.GIS.WebAPI.UI.Modify'></a>

## Modify Class

```csharp
public static class Modify
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Modify
### Methods

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table)'></a>

## Modify\.Append\(this Table, Table\) Method

Appends every row of one building data table to another, aligning the columns by name\.

The two tables carry the same column set (the same projection), but a page's column order is not guaranteed to repeat - the upstream does not promise the columns arrive in the same positions on every page - so each appended row is re-aligned by column name rather than trusted to its position on the page. A cell the canonical table does not carry, or that holds no value, is not filed: the solver's `row[column.Index]` answers null for it, the same answer a range rule gives for a missing value.

The page is read through its live enumeration, never through `Rows`, which clones every row it hands out; the merge is the one reader of a page, and the page is discarded once merged. The rows are filed by value rather than handed over: `AddRow(Row)` keeps a row's own index when the table has room for it, so a page row, indexed from 0, would overwrite the canonical table's row of the same index instead of being appended.

When [into](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table).into 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table\)\.into') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') the [page](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table).page 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table\)\.page') is returned as the new table - it is the caller's own page, freshly parsed, so nothing needs cloning.

```csharp
public static DiGi.Core.IO.Table.Classes.Table? Append(this DiGi.Core.IO.Table.Classes.Table? into, DiGi.Core.IO.Table.Classes.Table? page);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table).into'></a>

`into` [DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')

The table the rows are appended to\. This value can be null, in which case the page is returned as the new table\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table).page'></a>

`page` [DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')

The table whose rows are appended\. This value can be null, in which case [into](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table).into 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table\)\.into') is returned unchanged\.

#### Returns
[DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')  
The table carrying the appended rows, or [into](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table).into 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table\)\.into') when [page](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table).page 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table\)\.page') is null or carries no rows\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_)'></a>

## Modify\.Append\(this Table, Table, string, HashSet\<string\>\) Method

Appends the rows of a page to a table, merging the columns by name, and skips every row whose key is already in [keys](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_).keys 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table, string, System\.Collections\.Generic\.HashSet\<string\>\)\.keys')\.

A physical-order read of a county part can hand the same building over twice: a row rewritten while the part is paged moves to a new heap position, and a new position ahead of the walk is read again (DiGi.GIS.WebAPI#40). Within one part the building's key is its reference, so the caller passes the part's reference column and one set per part; the first copy read is kept. A row without a key value is always appended - nothing can say it repeats.

The set is filled as rows are appended, so a key repeated inside one page is dropped as well. With no key column, or a page that lacks it, this is [Append\(this Table, Table\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table) 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table\)').

```csharp
public static DiGi.Core.IO.Table.Classes.Table? Append(this DiGi.Core.IO.Table.Classes.Table? into, DiGi.Core.IO.Table.Classes.Table? page, string? keyColumnName, System.Collections.Generic.HashSet<string>? keys);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_).into'></a>

`into` [DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')

The table to append to\. This value can be null, in which case a table with the page's columns is started\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_).page'></a>

`page` [DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')

The page whose rows are appended\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_).keyColumnName'></a>

`keyColumnName` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The name of the column whose value identifies a row\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_).keys'></a>

`keys` [System\.Collections\.Generic\.HashSet&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.hashset-1 'System\.Collections\.Generic\.HashSet\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.hashset-1 'System\.Collections\.Generic\.HashSet\`1')

The keys already appended; updated with every key appended\. This value can be null\.

#### Returns
[DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')  
The table the rows were appended to, or [into](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_).into 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table, string, System\.Collections\.Generic\.HashSet\<string\>\)\.into') when the page holds no rows\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Cancel(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid)'></a>

## Modify\.Cancel\(this SolarJobQueue, Guid\) Method

Cancels a background solar radiation job\. A queued job leaves the queue at once and is never calculated\. A running calculation cannot be interrupted \(`ShadingSolver.Solve` takes no cancellation token\), so it runs to its end and its results are discarded\. A finished job is left as it is\.

The job stays readable, in the [Cancelled](DiGi.GIS.WebAPI.UI.Enums.md#DiGi.GIS.WebAPI.UI.Enums.SolarJobStatus.Cancelled 'DiGi\.GIS\.WebAPI\.UI\.Enums\.SolarJobStatus\.Cancelled') state, until it expires.

```csharp
public static bool Cancel(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue, System.Guid id);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.Cancel(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue of jobs\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Cancel(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The unique identifier of the job\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
True when the job exists \(whatever its state\); false when it is unknown or has expired\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.BoundingBox2D,double)'></a>

## Modify\.Clip\(this Mesh3D, BoundingBox2D, double\) Method

Clips a 3D mesh in plan view to the rectangular boundary defined by the specified [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')\.

```csharp
public static DiGi.Geometry.Spatial.Classes.Mesh3D? Clip(this DiGi.Geometry.Spatial.Classes.Mesh3D? mesh3D, DiGi.Geometry.Planar.Classes.BoundingBox2D? boundingBox2D, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.BoundingBox2D,double).mesh3D'></a>

`mesh3D` [DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D')

The mesh to clip\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.BoundingBox2D,double).boundingBox2D'></a>

`boundingBox2D` [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')

The bounding box defining the allowed plan view boundary\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.BoundingBox2D,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used for the plan view clipping\.

#### Returns
[DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D')  
A new [DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D') clipped to the rectangular boundary, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if no geometry remains\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Circle2D,int,double)'></a>

## Modify\.Clip\(this Mesh3D, Circle2D, int, double\) Method

Clips a 3D mesh in plan view to the regular circular boundary defined by the specified [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')\.

```csharp
public static DiGi.Geometry.Spatial.Classes.Mesh3D? Clip(this DiGi.Geometry.Spatial.Classes.Mesh3D? mesh3D, DiGi.Geometry.Planar.Classes.Circle2D? circle2D, int segmentCount=64, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Circle2D,int,double).mesh3D'></a>

`mesh3D` [DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D')

The mesh to clip\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Circle2D,int,double).circle2D'></a>

`circle2D` [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')

The circle defining the allowed plan view boundary\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Circle2D,int,double).segmentCount'></a>

`segmentCount` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of segments used to discretize the circular boundary\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Circle2D,int,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used for the plan view clipping\.

#### Returns
[DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D')  
A new [DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D') clipped to the circular boundary, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if no geometry remains\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Polygon2D,double)'></a>

## Modify\.Clip\(this Mesh3D, Polygon2D, double\) Method

Clips a 3D mesh in plan view to the interior of the specified boundary polygon\.

```csharp
public static DiGi.Geometry.Spatial.Classes.Mesh3D? Clip(this DiGi.Geometry.Spatial.Classes.Mesh3D? mesh3D, DiGi.Geometry.Planar.Classes.Polygon2D? boundaryPolygon, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Polygon2D,double).mesh3D'></a>

`mesh3D` [DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D')

The mesh to clip\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Polygon2D,double).boundaryPolygon'></a>

`boundaryPolygon` [DiGi\.Geometry\.Planar\.Classes\.Polygon2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygon2d 'DiGi\.Geometry\.Planar\.Classes\.Polygon2D')

The boundary polygon defining the allowed plan view region\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Clip(thisDiGi.Geometry.Spatial.Classes.Mesh3D,DiGi.Geometry.Planar.Classes.Polygon2D,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used for the plan view clipping\.

#### Returns
[DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D')  
A new [DiGi\.Geometry\.Spatial\.Classes\.Mesh3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.mesh3d 'DiGi\.Geometry\.Spatial\.Classes\.Mesh3D') clipped to the boundary polygon, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if no geometry remains\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Reduce(thisSystem.Collections.Generic.List_DiGi.Geometry.Planar.Classes.Point2D_,System.Nullable_double_,int)'></a>

## Modify\.Reduce\(this List\<Point2D\>, Nullable\<double\>, int\) Method

Reduces the number of points in a list using a sampling factor, ensuring a minimum count is maintained\.

```csharp
public static void Reduce(this System.Collections.Generic.List<DiGi.Geometry.Planar.Classes.Point2D>? point2Ds, System.Nullable<double> factor, int minCount=100);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.Reduce(thisSystem.Collections.Generic.List_DiGi.Geometry.Planar.Classes.Point2D_,System.Nullable_double_,int).point2Ds'></a>

`point2Ds` [System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[DiGi\.Geometry\.Planar\.Classes\.Point2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.point2d 'DiGi\.Geometry\.Planar\.Classes\.Point2D')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')

The list of [DiGi\.Geometry\.Planar\.Classes\.Point2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.point2d 'DiGi\.Geometry\.Planar\.Classes\.Point2D') objects to be reduced\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Reduce(thisSystem.Collections.Generic.List_DiGi.Geometry.Planar.Classes.Point2D_,System.Nullable_double_,int).factor'></a>

`factor` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The reduction factor used to determine the target number of points\. A value between 0 and 1\. If null or NaN, no reduction is performed\.

<a name='DiGi.GIS.WebAPI.UI.Modify.Reduce(thisSystem.Collections.Generic.List_DiGi.Geometry.Planar.Classes.Point2D_,System.Nullable_double_,int).minCount'></a>

`minCount` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The minimum number of points that should remain in the list after reduction\. Defaults to 100\.

<a name='DiGi.GIS.WebAPI.UI.Modify.RemoveExpired(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue)'></a>

## Modify\.RemoveExpired\(this SolarJobQueue\) Method

Removes every background solar radiation job that finished, failed or was cancelled more than [SolarJobResultRetentionMinutes](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.SolarJobResultRetentionMinutes 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.SolarJobResultRetentionMinutes') minutes ago, together with its results\. Queued and running jobs never expire\.

Called by every read and write of the queue, so no timer is needed.

```csharp
public static int RemoveExpired(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.RemoveExpired(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue of jobs\.

#### Returns
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')  
The number of jobs removed\.

<a name='DiGi.GIS.WebAPI.UI.Modify.SolveAsync(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob,System.Threading.SemaphoreSlim,System.Action_string_,System.Threading.CancellationToken)'></a>

## Modify\.SolveAsync\(this SolarJobQueue, SolarJob, SemaphoreSlim, Action\<string\>, CancellationToken\) Method

Runs a queued background solar radiation job behind the solve gate it shares with the synchronous requests: waits for the gate, marks the job [Running](DiGi.GIS.WebAPI.UI.Enums.md#DiGi.GIS.WebAPI.UI.Enums.SolarJobStatus.Running 'DiGi\.GIS\.WebAPI\.UI\.Enums\.SolarJobStatus\.Running'), runs its prepared calculation and marks it [Completed](DiGi.GIS.WebAPI.UI.Enums.md#DiGi.GIS.WebAPI.UI.Enums.SolarJobStatus.Completed 'DiGi\.GIS\.WebAPI\.UI\.Enums\.SolarJobStatus\.Completed') with the results, or [Failed](DiGi.GIS.WebAPI.UI.Enums.md#DiGi.GIS.WebAPI.UI.Enums.SolarJobStatus.Failed 'DiGi\.GIS\.WebAPI\.UI\.Enums\.SolarJobStatus\.Failed') with the error text when the calculation throws or gives no result\.

A job cancelled before it starts is skipped without taking the gate; one cancelled while it runs keeps the [Cancelled](DiGi.GIS.WebAPI.UI.Enums.md#DiGi.GIS.WebAPI.UI.Enums.SolarJobStatus.Cancelled 'DiGi\.GIS\.WebAPI\.UI\.Enums\.SolarJobStatus\.Cancelled') state and its results are discarded. Either way the calculation and the inputs it holds are released, and only a completed job keeps its building and neighbours, for its scene, until it expires. The job stays [Queued](DiGi.GIS.WebAPI.UI.Enums.md#DiGi.GIS.WebAPI.UI.Enums.SolarJobStatus.Queued 'DiGi\.GIS\.WebAPI\.UI\.Enums\.SolarJobStatus\.Queued') while it waits for the gate. Expired jobs are removed after each job, so memory is returned even when nobody reads the queue.

```csharp
public static System.Threading.Tasks.Task SolveAsync(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue, DiGi.GIS.WebAPI.UI.Classes.SolarJob? solarJob, System.Threading.SemaphoreSlim? semaphoreSlim, System.Action<string>? log=null, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.SolveAsync(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob,System.Threading.SemaphoreSlim,System.Action_string_,System.Threading.CancellationToken).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue the job belongs to\.

<a name='DiGi.GIS.WebAPI.UI.Modify.SolveAsync(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob,System.Threading.SemaphoreSlim,System.Action_string_,System.Threading.CancellationToken).solarJob'></a>

`solarJob` [SolarJob](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJob 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJob')

The job\.

<a name='DiGi.GIS.WebAPI.UI.Modify.SolveAsync(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob,System.Threading.SemaphoreSlim,System.Action_string_,System.Threading.CancellationToken).semaphoreSlim'></a>

`semaphoreSlim` [System\.Threading\.SemaphoreSlim](https://learn.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim 'System\.Threading\.SemaphoreSlim')

The gate shared by every solar radiation solve on this host, registered under [SolarSolveGateKey](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.SolarSolveGateKey 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.SolarSolveGateKey')\.

<a name='DiGi.GIS.WebAPI.UI.Modify.SolveAsync(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob,System.Threading.SemaphoreSlim,System.Action_string_,System.Threading.CancellationToken).log'></a>

`log` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

Receives one line per job that ran, or null for none\.

<a name='DiGi.GIS.WebAPI.UI.Modify.SolveAsync(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob,System.Threading.SemaphoreSlim,System.Action_string_,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that stops the wait for the gate; the calculation itself cannot be interrupted\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task that completes when the job has run or was skipped\.

<a name='DiGi.GIS.WebAPI.UI.Modify.TryEnqueue(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob)'></a>

## Modify\.TryEnqueue\(this SolarJobQueue, SolarJob\) Method

Queues a background solar radiation job for its consumer, stamping its creation time and queue order, unless [SolarJobQueueLengthMax](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.SolarJobQueueLengthMax 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.SolarJobQueueLengthMax') jobs are already waiting\.

The queue length counts the queued jobs, not the channel: a cancelled job has left the count although its consumer has not reached it yet (DiGi.GIS.WebAPI.UI#60).

```csharp
public static bool TryEnqueue(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue, DiGi.GIS.WebAPI.UI.Classes.SolarJob? solarJob);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Modify.TryEnqueue(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue of jobs\.

<a name='DiGi.GIS.WebAPI.UI.Modify.TryEnqueue(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,DiGi.GIS.WebAPI.UI.Classes.SolarJob).solarJob'></a>

`solarJob` [SolarJob](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJob 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJob')

The job, in the [Queued](DiGi.GIS.WebAPI.UI.Enums.md#DiGi.GIS.WebAPI.UI.Enums.SolarJobStatus.Queued 'DiGi\.GIS\.WebAPI\.UI\.Enums\.SolarJobStatus\.Queued') state and not queued before\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
True when the job was queued; false when the queue is full or the arguments are invalid\.

<a name='DiGi.GIS.WebAPI.UI.Query'></a>

## Query Class

```csharp
public static class Query
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Query
### Methods

<a name='DiGi.GIS.WebAPI.UI.Query.AreaPolygonAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken)'></a>

## Query\.AreaPolygonAsync\(this HttpClient, int, CancellationToken\) Method

Fetches the boundary polygon of the selected administrative area, for clipping the county\-wide building data down to the area when it is below county level\.

A municipality or subdivision is a subset of its county, so the county's buildings must be kept only where they fall inside the area's boundary. The polygon is read from `itembyid` and sits in the same planar coordinate system as the building rows' `internal_point_x`/`internal_point_y`, so no transformation is needed before the point-in-polygon test.

```csharp
public static System.Threading.Tasks.Task<DiGi.Geometry.Planar.Classes.PolygonalFace2D?> AreaPolygonAsync(this System.Net.Http.HttpClient? httpClient, int id, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.AreaPolygonAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.AreaPolygonAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken).id'></a>

`id` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The unique identifier of the selected administrative area\.

<a name='DiGi.GIS.WebAPI.UI.Query.AreaPolygonAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.Geometry\.Planar\.Classes\.PolygonalFace2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygonalface2d 'DiGi\.Geometry\.Planar\.Classes\.PolygonalFace2D')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The area's boundary polygon, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the upstream is unreachable or the area carries no geometry\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DCentroidsAsync(thisSystem.Net.Http.HttpClient,int,int,System.Threading.CancellationToken)'></a>

## Query\.Building2DCentroidsAsync\(this HttpClient, int, int, CancellationToken\) Method

Reads the bounding\-box centres of every building of an administrative area from the GIS Web API, as the view models the Typology area view draws its dots from\.

The compact endpoint [Building2DCentroidsUri](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.Building2DCentroidsUri 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.Building2DCentroidsUri') is read with [ToDiGi\_Building2DCentroidViewModels\(string\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Convert.ToDiGi_Building2DCentroidViewModels(string) 'DiGi\.GIS\.WebAPI\.UI\.Convert\.ToDiGi\_Building2DCentroidViewModels\(string\)'). It answers the same buildings as the full one without a `_type` and four property names per building: 15.9 MB and 2.1-2.6 s for county 1465 through the full endpoint (DiGi.GIS.WebAPI.UI#29).

A compact request that times out on a cold partition is retried once with a doubled command timeout.

```csharp
public static System.Threading.Tasks.Task<System.Collections.Generic.List<DiGi.GIS.WebAPI.UI.ViewModels.Building2DCentroidViewModel>?> Building2DCentroidsAsync(this System.Net.Http.HttpClient? httpClient, int administrativeAreal2DId, int commandTimeout=30, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DCentroidsAsync(thisSystem.Net.Http.HttpClient,int,int,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DCentroidsAsync(thisSystem.Net.Http.HttpClient,int,int,System.Threading.CancellationToken).administrativeAreal2DId'></a>

`administrativeAreal2DId` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The unique identifier of the administrative area\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DCentroidsAsync(thisSystem.Net.Http.HttpClient,int,int,System.Threading.CancellationToken).commandTimeout'></a>

`commandTimeout` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The upstream command timeout in seconds for the first attempt\. Defaults to 30\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DCentroidsAsync(thisSystem.Net.Http.HttpClient,int,int,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[Building2DCentroidViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.Building2DCentroidViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.Building2DCentroidViewModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The centroids \(empty when the area holds none\), or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the upstream answered nothing\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken)'></a>

## Query\.Building2DReferenceAsync\(this HttpClient, string, Nullable\<int\>, CancellationToken\) Method

Asynchronously reads the GIS Web API reference record of a building\.

Several panels of the building details page each need this same record for the identifiers and the administrative context it carries, so the lookup lives here rather than being spelled out again in every one of them.

Building data is partitioned per county, so [countyId](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).countyId 'DiGi\.GIS\.WebAPI\.UI\.Query\.Building2DReferenceAsync\(this System\.Net\.Http\.HttpClient, string, System\.Nullable\<int\>, System\.Threading\.CancellationToken\)\.countyId') addresses the data set the reference belongs to. Without it the GIS Web API resolves the reference to the lowest county part holding it, which is only unambiguous while no building is filed under two parts of the same county - pass it whenever it is known.

```csharp
public static System.Threading.Tasks.Task<DiGi.GIS.PostgreSQL.Classes.Building2DReference?> Building2DReferenceAsync(this System.Net.Http.HttpClient? httpClient, string? reference, System.Nullable<int> countyId, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The reference of the building\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).countyId'></a>

`countyId` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The identifier of the county part the building is filed under\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.GIS\.PostgreSQL\.Classes\.Building2DReference](https://learn.microsoft.com/en-us/dotnet/api/digi.gis.postgresql.classes.building2dreference 'DiGi\.GIS\.PostgreSQL\.Classes\.Building2DReference')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The reference record, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there is none\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceResponseAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken)'></a>

## Query\.Building2DReferenceResponseAsync\(this HttpClient, string, Nullable\<int\>, CancellationToken\) Method

Asynchronously reads the GIS Web API reference record of a building while preserving the status the service answered with\.

The status-preserving counterpart of [Building2DReferenceAsync\(this HttpClient, string, Nullable&lt;int&gt;, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.Building2DReferenceAsync\(this System\.Net\.Http\.HttpClient, string, System\.Nullable\<int\>, System\.Threading\.CancellationToken\)'): where that read collapses every failure into [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') so a panel assembled from several independent requests survives one of them coming back empty, this one reports the status, so a caller whose outcome must name the cause can tell a refusal (or a fault) from an absence - the Orto Data direct-mode read is exactly such a caller (issue #48). See [WebAPIResponse](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse 'DiGi\.GIS\.WebAPI\.UI\.Classes\.WebAPIResponse') for why absence and refusal must not be the same answer.

[null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') is still returned for the failures that carry no status at all: no client, no URL, the service unreachable, or the caller cancelling. Those are the cases where nothing was answered, as opposed to something being refused.

Building data is partitioned per county, so [countyId](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.Building2DReferenceResponseAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).countyId 'DiGi\.GIS\.WebAPI\.UI\.Query\.Building2DReferenceResponseAsync\(this System\.Net\.Http\.HttpClient, string, System\.Nullable\<int\>, System\.Threading\.CancellationToken\)\.countyId') addresses the data set the reference belongs to. Without it the GIS Web API resolves the reference to the lowest county part holding it, which is only unambiguous while no building is filed under two parts of the same county - pass it whenever it is known.

The request is made anonymously: `gis/building2D/building2Dreferencebyreference` is not session-gated, matching [Building2DReferenceAsync\(this HttpClient, string, Nullable&lt;int&gt;, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.Building2DReferenceAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.Building2DReferenceAsync\(this System\.Net\.Http\.HttpClient, string, System\.Nullable\<int\>, System\.Threading\.CancellationToken\)').

```csharp
public static System.Threading.Tasks.Task<DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse?> Building2DReferenceResponseAsync(this System.Net.Http.HttpClient? httpClient, string? reference, System.Nullable<int> countyId, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceResponseAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceResponseAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The reference of the building\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceResponseAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).countyId'></a>

`countyId` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The identifier of the county part the building is filed under\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.Building2DReferenceResponseAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[WebAPIResponse](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse 'DiGi\.GIS\.WebAPI\.UI\.Classes\.WebAPIResponse')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The status and body the GIS Web API answered with, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when it answered nothing at all\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataColumnsAsync(thisSystem.Net.Http.HttpClient,System.Threading.CancellationToken)'></a>

## Query\.BuildingDataColumnsAsync\(this HttpClient, CancellationToken\) Method

Asynchronously reads the columns of the building data table from the GIS Web API\.

The catalog is read live on every call: it is the reference every Typology definition is resolved against, and a definition must never be validated against a column list older than the one the page offered.

```csharp
public static System.Threading.Tasks.Task<System.Collections.Generic.List<DiGi.PostgreSQL.Table.Classes.Column>?> BuildingDataColumnsAsync(this System.Net.Http.HttpClient? httpClient, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataColumnsAsync(thisSystem.Net.Http.HttpClient,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataColumnsAsync(thisSystem.Net.Http.HttpClient,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The columns, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the GIS Web API answers nothing or cannot be reached\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken)'></a>

## Query\.BuildingDataCountAsync\(this HttpClient, int, CancellationToken\) Method

Asynchronously reads the number of building data rows one county part holds from the GIS Web API\.

The cheapest question the table answers (`GET gis/BuildingData/countbycountyid`, an exact count on one partition - 0.15 s on the largest parts), asked before a single page is fetched so that an area above the solve ceiling is refused in seconds rather than after minutes of paging. The upstream answers 404 for a county part that has no building data partition at all; that is a part holding nothing, not a failure, so it counts as zero. [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') is every other way of not getting a number: a failure status, an unreachable service, a body that is not an integer.

```csharp
public static System.Threading.Tasks.Task<System.Nullable<long>> BuildingDataCountAsync(this System.Net.Http.HttpClient? httpClient, int countyId, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken).countyId'></a>

`countyId` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The county part identifier whose rows are counted\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,int,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int64](https://learn.microsoft.com/en-us/dotnet/api/system.int64 'System\.Int64')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The row count, 0 when the part has no partition, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the upstream answered nothing usable\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Threading.CancellationToken)'></a>

## Query\.BuildingDataCountAsync\(this HttpClient, IEnumerable\<int\>, CancellationToken\) Method

Asynchronously reads the number of building data rows a set of county parts holds together, one part at a time\.

The pre-flight of a solve: the parts are counted sequentially (the deployed host is queried one request at a time, never fanned out) and summed. A part whose count cannot be read makes the sum unknown - [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') - rather than an understatement, so a caller comparing it with a ceiling does not let an area through on a partial figure; the fetch itself still stops at the ceiling.

```csharp
public static System.Threading.Tasks.Task<System.Nullable<long>> BuildingDataCountAsync(this System.Net.Http.HttpClient? httpClient, System.Collections.Generic.IEnumerable<int>? countyIds, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Threading.CancellationToken).countyIds'></a>

`countyIds` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The county part identifiers whose rows are counted; a part listed twice is counted once\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataCountAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int64](https://learn.microsoft.com/en-us/dotnet/api/system.int64 'System\.Int64')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The row count over every part, 0 for no parts, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when any part could not be counted\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken)'></a>

## Query\.BuildingDataTableAsync\(this HttpClient, int, List\<string\>, Action\<string\>, int, int, CancellationToken\) Method

Fetches every building data row for one county part from the GIS Web API, following the keyset cursor until the part is exhausted\.

The upstream `tablebybuildingdatabypagingparameter` caps a single page at 10 000 rows, and a county part routinely holds more - part 76453 of code 2404 holds 100 543, part 16580 of code 0620 holds 93 672 - so one request would silently return only the first 10 000 buildings of such a part. The part is therefore read page by page.

The pages are asked for in <b>physical order</b> (`PhysicalOrder = true`, DiGi.GIS.WebAPI#40): the part is read sequentially from the heap instead of one random heap read per row in reference order, which is what bounded the solve - 368-654 s for a cold 155 307-row part, all of it spent in the database (DiGi.GIS.WebAPI.UI#29). The next page's cursor arrives in the [NextCursorHeaderName](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.NextCursorHeaderName 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.NextCursorHeaderName') response header, and a response without it ends the part. A building rewritten while its part is paged can come back twice, so rows are deduplicated on `Reference` within the part ([Append\(this Table, Table, string, HashSet&lt;string&gt;\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table,string,System.Collections.Generic.HashSet_string_) 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table, string, System\.Collections\.Generic\.HashSet\<string\>\)')).

Each page is parsed by [TableAsync\(Stream, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.TableAsync(System.IO.Stream,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Create\.TableAsync\(System\.IO\.Stream, System\.Threading\.CancellationToken\)') straight from the response stream, so the columns arrive as the solver's [DiGi\.Core\.IO\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.column 'DiGi\.Core\.IO\.Table\.Classes\.Column') and every cell typed to the column's declared type - the table is already the type the Typology solver classifies, no bridge needed. The pages are read through their live enumeration, never through `Rows`, which clones every row it hands out.

An upstream 404 is the part holding no building data partition, not a failure: it answers an empty table at once, so a county with nothing stored reads as "no buildings" rather than "service unavailable". Every other failure status, and a transient exception, is retried once: the known cause is a command timeout on a cold partition, and the retry succeeds because the partition is warm by then. A second failure is not retried - it is a genuine defect, not a cold start (Coding - Deployed WebAPI, section 4).

The read stops early once the rows fetched so far exceed [maxRowCount](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).maxRowCount 'DiGi\.GIS\.WebAPI\.UI\.Query\.BuildingDataTableAsync\(this System\.Net\.Http\.HttpClient, int, System\.Collections\.Generic\.List\<string\>, System\.Action\<string\>, int, int, System\.Threading\.CancellationToken\)\.maxRowCount'): the caller refuses such a part anyway, so the remaining pages would only cost time. The table returned then carries more rows than the ceiling, which is how the caller tells.

A page's column order is not guaranteed to repeat, so successive pages are merged by column name, not by index.

```csharp
public static System.Threading.Tasks.Task<DiGi.Core.IO.Table.Classes.Table?> BuildingDataTableAsync(this System.Net.Http.HttpClient? httpClient, int countyId, System.Collections.Generic.List<string> columnUniqueIds, System.Action<string>? log=null, int maxRowCount=int.MaxValue, int commandTimeout=600, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).countyId'></a>

`countyId` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The county part identifier that scopes the building data\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).columnUniqueIds'></a>

`columnUniqueIds` [System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')

The column slugs to project: the definition's chain columns plus `reference`\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).log'></a>

`log` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

The callback that receives the part's progress: its page count and row count on success, its failure on the way out\. This value can be null, in which case nothing is logged\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).maxRowCount'></a>

`maxRowCount` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of rows above which the read stops early\. Defaults to no limit\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).commandTimeout'></a>

`commandTimeout` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The upstream command timeout in seconds\. Defaults to 600\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,int,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The part's complete table \(empty when the part holds no building data\), or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when a page fails even after its retry, when the part cannot be paged, or when the upstream is unreachable\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken)'></a>

## Query\.BuildingDataTableAsync\(this HttpClient, IEnumerable\<int\>, List\<string\>, Action\<string\>, int, int, CancellationToken\) Method

Fetches the building data rows of every county part of an area into one table, one part after another\.

The parts are read sequentially - the deployed host is queried one request at a time, never fanned out (Coding - Deployed WebAPI, section 4); reading parts at once was measured not to help, because the cost is the database reading its heap and parallel reads only queue more of it on the same disk (DiGi.GIS.WebAPI.UI#29) - and merged by column name through [Append\(this Table, Table\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Modify.Append(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Core.IO.Table.Classes.Table) 'DiGi\.GIS\.WebAPI\.UI\.Modify\.Append\(this DiGi\.Core\.IO\.Table\.Classes\.Table, DiGi\.Core\.IO\.Table\.Classes\.Table\)'). A part listed twice is read once. One part failing does not fail the area: the rest are collected and the failure is logged; every part failing is the upstream answering nothing, which the caller reads as unavailable. A part holding no building data contributes nothing and still counts as read, so an area whose parts are all empty answers an empty table rather than [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null').

The read stops as soon as the merged rows exceed [maxRowCount](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).maxRowCount 'DiGi\.GIS\.WebAPI\.UI\.Query\.BuildingDataTableAsync\(this System\.Net\.Http\.HttpClient, System\.Collections\.Generic\.IEnumerable\<int\>, System\.Collections\.Generic\.List\<string\>, System\.Action\<string\>, int, int, System\.Threading\.CancellationToken\)\.maxRowCount') - the returned table then carries more rows than the ceiling and the caller refuses it - so an area far above the ceiling costs one part and a page, not the whole area.

```csharp
public static System.Threading.Tasks.Task<DiGi.Core.IO.Table.Classes.Table?> BuildingDataTableAsync(this System.Net.Http.HttpClient? httpClient, System.Collections.Generic.IEnumerable<int>? countyIds, System.Collections.Generic.List<string> columnUniqueIds, System.Action<string>? log=null, int maxRowCount=int.MaxValue, int commandTimeout=600, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).countyIds'></a>

`countyIds` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The county part identifiers that scope the building data\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).columnUniqueIds'></a>

`columnUniqueIds` [System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')

The column slugs to project: the definition's chain columns plus `reference`\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).log'></a>

`log` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

The callback that receives each part's progress and the area's summary\. This value can be null, in which case nothing is logged\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).maxRowCount'></a>

`maxRowCount` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of merged rows above which the read stops early\. Defaults to no limit\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).commandTimeout'></a>

`commandTimeout` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The upstream command timeout in seconds\. Defaults to 600\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingDataTableAsync(thisSystem.Net.Http.HttpClient,System.Collections.Generic.IEnumerable_int_,System.Collections.Generic.List_string_,System.Action_string_,int,int,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The merged table \(empty when every part read holds nothing\), or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there are no parts or none could be read\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,long,System.Nullable_int_,System.Threading.CancellationToken)'></a>

## Query\.BuildingModelAsync\(this HttpClient, long, Nullable\<int\>, CancellationToken\) Method

Asynchronously retrieves the 3D [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel') stored in the database for the building with the specified unique identifier\.

```csharp
public static System.Threading.Tasks.Task<DiGi.Analytical.Building.Classes.BuildingModel?> BuildingModelAsync(this System.Net.Http.HttpClient? httpClient, long id, System.Nullable<int> countyId=null, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,long,System.Nullable_int_,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,long,System.Nullable_int_,System.Threading.CancellationToken).id'></a>

`id` [System\.Int64](https://learn.microsoft.com/en-us/dotnet/api/system.int64 'System\.Int64')

The unique identifier of the building\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,long,System.Nullable_int_,System.Threading.CancellationToken).countyId'></a>

`countyId` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The optional unique identifier of the county associated with the building\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,long,System.Nullable_int_,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The stored [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel'), or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if the building could not be found\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken)'></a>

## Query\.BuildingModelAsync\(this HttpClient, string, Nullable\<int\>, CancellationToken\) Method

Asynchronously retrieves the 3D [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel') stored in the database for the specified cadastral building reference\.

```csharp
public static System.Threading.Tasks.Task<DiGi.Analytical.Building.Classes.BuildingModel?> BuildingModelAsync(this System.Net.Http.HttpClient? httpClient, string? reference, System.Nullable<int> countyId=null, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The cadastral reference of the building\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).countyId'></a>

`countyId` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The optional unique identifier of the county associated with the building\.

<a name='DiGi.GIS.WebAPI.UI.Query.BuildingModelAsync(thisSystem.Net.Http.HttpClient,string,System.Nullable_int_,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The stored [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel'), or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if the building could not be found\.

<a name='DiGi.GIS.WebAPI.UI.Query.BytesAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken)'></a>

## Query\.BytesAsync\(this HttpClient, string, CancellationToken\) Method

Asynchronously reads the body of a GIS Web API response as bytes, for the payloads that are not JSON\.

Every way of not getting a body collapses into [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'): the service answered with a failure status, answered with nothing, was unreachable, or the request was cancelled - for the reasons given on [JsonAsync\(this HttpClient, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.JsonAsync\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)'). The Orto Data image relay maps that absence to a 404 of its own, which the page turns into a hidden card, so a missing photo degrades the grid rather than failing the page.

Sends no session token: the endpoint this serves (the orthophoto image read) is anonymous upstream. A bearer-carrying variant belongs on [ResponseAsync\(this HttpClient, HttpMethod, string, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.ResponseAsync(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.ResponseAsync\(this System\.Net\.Http\.HttpClient, System\.Net\.Http\.HttpMethod, string, string, System\.Threading\.CancellationToken\)') if one is ever needed.

```csharp
public static System.Threading.Tasks.Task<byte[]?> BytesAsync(this System.Net.Http.HttpClient? httpClient, string? requestUri, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.BytesAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BytesAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The GIS Web API URL to read\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.BytesAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Byte](https://learn.microsoft.com/en-us/dotnet/api/system.byte 'System\.Byte')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The response body, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there is none\.

<a name='DiGi.GIS.WebAPI.UI.Query.CasterTriangleCount(thisDiGi.Solar.Classes.ShadingModel,double)'></a>

## Query\.CasterTriangleCount\(this ShadingModel, double\) Method

Counts the triangles of the shading\-only elements of a shading model \- the neighbours and the analysed building's own non\-receiving components \- which every receiver is solved against\.

The elements are triangulated exactly as [DiGi\.Solar\.Classes\.ShadingSolver\.Solve](https://learn.microsoft.com/en-us/dotnet/api/digi.solar.classes.shadingsolver.solve 'DiGi\.Solar\.Classes\.ShadingSolver\.Solve') triangulates its casters, so the count is the quantity [SolarCasterTriangleCountMax](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.SolarCasterTriangleCountMax 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.SolarCasterTriangleCountMax') was measured on (DiGi-Organization/DiGi.Solar#7). The receivers' own triangles are not counted.

```csharp
public static int CasterTriangleCount(this DiGi.Solar.Classes.ShadingModel? shadingModel, double tolerance=1E-06);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.CasterTriangleCount(thisDiGi.Solar.Classes.ShadingModel,double).shadingModel'></a>

`shadingModel` [DiGi\.Solar\.Classes\.ShadingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.solar.classes.shadingmodel 'DiGi\.Solar\.Classes\.ShadingModel')

The shading model\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.CasterTriangleCount(thisDiGi.Solar.Classes.ShadingModel,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance tolerance used by the triangulation\.

#### Returns
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')  
The number of triangles, or 0 when the model is null or has no shading\-only element\.

<a name='DiGi.GIS.WebAPI.UI.Query.ChildAreasAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken)'></a>

## Query\.ChildAreasAsync\(this HttpClient, string, AdministrativeArealType, CancellationToken\) Method

Lists the areas one level below an area too large for a Typology solve, with their building counts, so the area view can offer a smaller area instead of an error \(DiGi\.GIS\.WebAPI\.UI\#29, B2\)\.

A <b>voivodeship</b> lists its counties: the county references whose code starts with the voivodeship's. The parts of a multi-part county are merged by code into one entry, with the lowest part identifier - a solve resolves every part from the code anyway. The count is the exact `countbycountyid` sum over the parts, one request per part, sequential. A county whose count cannot be read is still listed, with a null count.

The <b>country</b> lists its voivodeships, merged by code the same way and uncounted: each one holds hundreds of thousands of buildings, above the solve ceiling, so only its own county list can be opened.

Entries are sorted by name under Polish collation, so `Łódzkie` follows `Lubuskie` rather than ending the list.

```csharp
public static System.Threading.Tasks.Task<System.Collections.Generic.List<DiGi.GIS.WebAPI.UI.ViewModels.TypologyChildAreaViewModel>?> ChildAreasAsync(this System.Net.Http.HttpClient? httpClient, string? code, DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType administrativeArealType, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ChildAreasAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the requests\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ChildAreasAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).code'></a>

`code` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The code of the area; required for a voivodeship\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ChildAreasAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).administrativeArealType'></a>

`administrativeArealType` [DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType](https://learn.microsoft.com/en-us/dotnet/api/digi.gis.postgresql.enums.administrativearealtype 'DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType')

The type of the area; [DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType\.Voivodeship](https://learn.microsoft.com/en-us/dotnet/api/digi.gis.postgresql.enums.administrativearealtype.voivodeship 'DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType\.Voivodeship') and [DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType\.Country](https://learn.microsoft.com/en-us/dotnet/api/digi.gis.postgresql.enums.administrativearealtype.country 'DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType\.Country') have children to list\.

<a name='DiGi.GIS.WebAPI.UI.Query.ChildAreasAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[TypologyChildAreaViewModel](DiGi.GIS.WebAPI.UI.ViewModels.md#DiGi.GIS.WebAPI.UI.ViewModels.TypologyChildAreaViewModel 'DiGi\.GIS\.WebAPI\.UI\.ViewModels\.TypologyChildAreaViewModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The child areas, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the type has no children to list here, the code is missing for a voivodeship, or the upstream answered nothing\.

<a name='DiGi.GIS.WebAPI.UI.Query.ClipByPolygon(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Geometry.Planar.Classes.PolygonalFace2D)'></a>

## Query\.ClipByPolygon\(this Table, PolygonalFace2D\) Method

Returns a new building data table carrying only the rows whose internal point falls inside the given boundary polygon, leaving the input table untouched\.

The row's `Internal Point X`/`Internal Point Y` are read by their column names, so the test holds whatever order the columns arrived in, and a row missing either coordinate is dropped: a building that cannot be located cannot be filed inside the area. A table that carries neither column is returned unchanged instead: dropping every such row would report an area as empty for a gap in the projection rather than in the data.

The county's rows are many and the boundary's vertices are many, so the test is not the polygon's own `Inside` - that copies the vertex list and ray-casts every edge on every call. Each point is first compared with the boundary's bounding box, which settles most of a county in a few comparisons, and the rest are answered by a prepared NetTopologySuite geometry, whose edge index makes the containment test logarithmic in the vertex count. A point exactly on the boundary is not contained, where `Inside` would refuse it within its tolerance instead - the same answer for every building that is not sitting on the line.

```csharp
public static DiGi.Core.IO.Table.Classes.Table? ClipByPolygon(this DiGi.Core.IO.Table.Classes.Table? table, DiGi.Geometry.Planar.Classes.PolygonalFace2D? polygonalFace2D);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ClipByPolygon(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Geometry.Planar.Classes.PolygonalFace2D).table'></a>

`table` [DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')

The building data table to clip\. This value can be null, in which case it is returned unchanged\.

<a name='DiGi.GIS.WebAPI.UI.Query.ClipByPolygon(thisDiGi.Core.IO.Table.Classes.Table,DiGi.Geometry.Planar.Classes.PolygonalFace2D).polygonalFace2D'></a>

`polygonalFace2D` [DiGi\.Geometry\.Planar\.Classes\.PolygonalFace2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.polygonalface2d 'DiGi\.Geometry\.Planar\.Classes\.PolygonalFace2D')

The area boundary the rows are kept inside\. This value can be null, in which case the table is returned unchanged\.

#### Returns
[DiGi\.Core\.IO\.Table\.Classes\.Table](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.table 'DiGi\.Core\.IO\.Table\.Classes\.Table')  
A new table carrying only the rows inside the polygon, or the input unchanged when it is null or carries no internal\-point columns\.

<a name='DiGi.GIS.WebAPI.UI.Query.Color(thisDiGi.Typology.Visual.Classes.TypologyAppearance)'></a>

## Query\.Color\(this TypologyAppearance\) Method

Reads the single color the Typology definition page shows for a bucket appearance\.

A [DiGi\.Typology\.Visual\.Classes\.TypologyAppearance](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.typologyappearance 'DiGi\.Typology\.Visual\.Classes\.TypologyAppearance') holds one appearance per shape kind; the page edits one color per bucket and writes it into every kind ([TypologyAppearance\(this Color\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.TypologyAppearance(thisDiGi.Core.Classes.Color) 'DiGi\.GIS\.WebAPI\.UI\.Create\.TypologyAppearance\(this DiGi\.Core\.Classes\.Color\)')), so any of them answers. The point appearance is preferred because the typology is displayed as points; a document written elsewhere may carry only some kinds, so the first appearance carrying a color is the fallback.

```csharp
public static DiGi.Core.Classes.Color? Color(this DiGi.Typology.Visual.Classes.TypologyAppearance? typologyAppearance);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.Color(thisDiGi.Typology.Visual.Classes.TypologyAppearance).typologyAppearance'></a>

`typologyAppearance` [DiGi\.Typology\.Visual\.Classes\.TypologyAppearance](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.typologyappearance 'DiGi\.Typology\.Visual\.Classes\.TypologyAppearance')

The bucket appearance\. This value can be null\.

#### Returns
[DiGi\.Core\.Classes\.Color](https://learn.microsoft.com/en-us/dotnet/api/digi.core.classes.color 'DiGi\.Core\.Classes\.Color')  
The color, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when no appearance carries one\.

<a name='DiGi.GIS.WebAPI.UI.Query.ColumnDictionary(System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_)'></a>

## Query\.ColumnDictionary\(IEnumerable\<Column\>\) Method

Indexes the building data columns by their unique identifier, the key a Typology definition addresses a column by\.

A column without a unique identifier is skipped; when two columns share one the first is kept, as the deployed catalog never lists a duplicate (194 columns, 194 distinct identifiers on 2026-09-12) and a later duplicate would otherwise throw on insertion.

```csharp
public static System.Collections.Generic.Dictionary<string,DiGi.PostgreSQL.Table.Classes.Column>? ColumnDictionary(System.Collections.Generic.IEnumerable<DiGi.PostgreSQL.Table.Classes.Column>? columns);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ColumnDictionary(System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).columns'></a>

`columns` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The columns\. This value can be null\.

#### Returns
[System\.Collections\.Generic\.Dictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')  
The columns by unique identifier, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there are none\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartIdsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken)'></a>

## Query\.CountyPartIdsAsync\(this HttpClient, string, AdministrativeArealType, CancellationToken\) Method

Resolves an administrative area to the county part identifiers whose building data a Typology solve reads, answering the outcome as a status the actions can relay\.

The resolution is [CountyPartsAsync\(this HttpClient, string, AdministrativeArealType, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.CountyPartsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.CountyPartsAsync\(this System\.Net\.Http\.HttpClient, string, DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType, System\.Threading\.CancellationToken\)'); this member reads its answer into identifiers, so the solve (`POST /typology/buildings`) and its pre-flight count (`GET /typology/buildingcount`) resolve an area the same way.

Outcomes: [Microsoft\.AspNetCore\.Http\.StatusCodes\.Status200OK](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.statuscodes.status200ok 'Microsoft\.AspNetCore\.Http\.StatusCodes\.Status200OK') with at least one identifier; [Microsoft\.AspNetCore\.Http\.StatusCodes\.Status404NotFound](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.statuscodes.status404notfound 'Microsoft\.AspNetCore\.Http\.StatusCodes\.Status404NotFound') when the area names no parts, the upstream's empty answer included; [Microsoft\.AspNetCore\.Http\.StatusCodes\.Status503ServiceUnavailable](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.statuscodes.status503serviceunavailable 'Microsoft\.AspNetCore\.Http\.StatusCodes\.Status503ServiceUnavailable') when the upstream refused, failed or answered nothing. A country resolves to no parts (404), because it is every part there is rather than a scope a solve reads.

```csharp
public static System.Threading.Tasks.Task<(int StatusCode,System.Collections.Generic.List<int>? CountyIds)> CountyPartIdsAsync(this System.Net.Http.HttpClient? httpClient, string? code, DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType administrativeArealType, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartIdsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartIdsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).code'></a>

`code` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The code of the administrative area\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartIdsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).administrativeArealType'></a>

`administrativeArealType` [DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType](https://learn.microsoft.com/en-us/dotnet/api/digi.gis.postgresql.enums.administrativearealtype 'DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType')

The type of the administrative area\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartIdsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[,](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The status of the resolution and, for 200, the distinct county part identifiers in the order the upstream named them\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken)'></a>

## Query\.CountyPartsAsync\(this HttpClient, string, AdministrativeArealType, CancellationToken\) Method

Resolves an administrative area code and type into the county part identifiers that scope a building data request, as the status and body the upstream answered with\.

Shared by `GET /typology/countyids` and `POST /typology/buildings` so both actions resolve parts through one code path. A county code maps to one identifier per polygon part (18 codes have several — see `Coding - GIS Administrative Data.md`), so the resolution goes through `idsbycode` rather than the single identifier the modal row carries.

[null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') is the answer for the ways of not getting parts that carry no status: the upstream is unreachable, or the code is blank. The rest is reported as the status the service answered with — an empty parts answer (the upstream's 404) stays the 404 the relay turns into the page's 204, an answered failure passes through as the refusal the page names (issue #40).

```csharp
public static System.Threading.Tasks.Task<DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse?> CountyPartsAsync(this System.Net.Http.HttpClient? httpClient, string code, DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType administrativeArealType, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).code'></a>

`code` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The administrative code of the selected area\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).administrativeArealType'></a>

`administrativeArealType` [DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType](https://learn.microsoft.com/en-us/dotnet/api/digi.gis.postgresql.enums.administrativearealtype 'DiGi\.GIS\.PostgreSQL\.Enums\.AdministrativeArealType')

The type of the selected area\.

<a name='DiGi.GIS.WebAPI.UI.Query.CountyPartsAsync(thisSystem.Net.Http.HttpClient,string,DiGi.GIS.PostgreSQL.Enums.AdministrativeArealType,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[WebAPIResponse](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse 'DiGi\.GIS\.WebAPI\.UI\.Classes\.WebAPIResponse')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The status and body the upstream answered with — a 200 carrying the county part identifiers \(empty for a country\), a 404 for an area that names no parts — or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the upstream answered nothing at all\.

<a name='DiGi.GIS.WebAPI.UI.Query.Hex(thisDiGi.Core.Classes.Color)'></a>

## Query\.Hex\(this Color\) Method

Renders a color as the `#rrggbb` string a color picker holds\.

The alpha channel is dropped: the Typology definition page edits opaque colors only, and `Core.Convert.ToDrawing(string)` reads an eight digit form as RGBA rather than ARGB, so emitting it would round-trip wrongly. DiGi.Core ships only the parser; this is its emitter for the page.

```csharp
public static string? Hex(this DiGi.Core.Classes.Color? color);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.Hex(thisDiGi.Core.Classes.Color).color'></a>

`color` [DiGi\.Core\.Classes\.Color](https://learn.microsoft.com/en-us/dotnet/api/digi.core.classes.color 'DiGi\.Core\.Classes\.Color')

The color to render\. This value can be null\.

#### Returns
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The lower case `#rrggbb` string, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when [color](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.Hex(thisDiGi.Core.Classes.Color).color 'DiGi\.GIS\.WebAPI\.UI\.Query\.Hex\(this DiGi\.Core\.Classes\.Color\)\.color') is null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ItemAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken)'></a>

## Query\.ItemAsync\<T\>\(this HttpClient, string, CancellationToken\) Method

Asynchronously reads a GIS Web API response and deserializes the first DiGi object it carries\.

The GIS Web API serializes a single object as a one element collection, so a by-identifier read and a by-criteria read are deserialized the same way and differ only in how many elements are worth looking at.

An absent body, a body that cannot be deserialized and an empty collection are all answered with [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'), for the reasons given on [JsonAsync\(this HttpClient, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.JsonAsync\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)').

```csharp
public static System.Threading.Tasks.Task<T?> ItemAsync<T>(this System.Net.Http.HttpClient? httpClient, string? requestUri, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken))
    where T : DiGi.Core.Interfaces.ISerializableObject;
```
#### Type parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ItemAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).T'></a>

`T`

The type of the object carried by the response\.
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ItemAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ItemAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The GIS Web API URL to read\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ItemAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[T](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.ItemAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).T 'DiGi\.GIS\.WebAPI\.UI\.Query\.ItemAsync\<T\>\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)\.T')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The first object carried by the response, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there is none\.

<a name='DiGi.GIS.WebAPI.UI.Query.ItemsAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken)'></a>

## Query\.ItemsAsync\<T\>\(this HttpClient, string, CancellationToken\) Method

Asynchronously reads a GIS Web API response and deserializes it into DiGi objects\.

An absent body and a body that cannot be deserialized are both answered with [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'), for the reasons given on [JsonAsync\(this HttpClient, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.JsonAsync\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)').

```csharp
public static System.Threading.Tasks.Task<System.Collections.Generic.List<T>?> ItemsAsync<T>(this System.Net.Http.HttpClient? httpClient, string? requestUri, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken))
    where T : DiGi.Core.Interfaces.ISerializableObject;
```
#### Type parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ItemsAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).T'></a>

`T`

The type of the objects carried by the response\.
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ItemsAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ItemsAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The GIS Web API URL to read\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ItemsAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[T](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.ItemsAsync_T_(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).T 'DiGi\.GIS\.WebAPI\.UI\.Query\.ItemsAsync\<T\>\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)\.T')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The objects carried by the response, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there are none\.

<a name='DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken)'></a>

## Query\.JsonAsync\(this HttpClient, string, CancellationToken\) Method

Asynchronously reads the body of a GIS Web API response\.

Every way of not getting a body collapses into [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'): the service answered with a failure status, answered with nothing, was unreachable, or the request was cancelled. This application renders a page out of several independent requests, so one of them coming back empty has to leave the rest of the page standing rather than fail it, and what to do about the absence (an empty panel, a hidden section, a not found page) is left to the caller.

The price is that "there is nothing here" and "the service is down" are indistinguishable to the caller; the GIS Web API logs which one it was.

```csharp
public static System.Threading.Tasks.Task<string?> JsonAsync(this System.Net.Http.HttpClient? httpClient, string? requestUri, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The GIS Web API URL to read\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The response body, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there is none\.

<a name='DiGi.GIS.WebAPI.UI.Query.PostJsonAsync_T_(thisSystem.Net.Http.HttpClient,string,T,System.Threading.CancellationToken)'></a>

## Query\.PostJsonAsync\<T\>\(this HttpClient, string, T, CancellationToken\) Method

Asynchronously posts a request body to the GIS Web API and reads the response body\.

The counterpart of [JsonAsync\(this HttpClient, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.JsonAsync\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)') for the endpoints that take their criteria in the body rather than in the query string, and it answers absence the same way - see that method for why.

The HTTP verb is kept in the name deliberately, matching `DiGi.WebAPI.Query.GetAsync`: the verb is the only thing separating this method from its sibling, so nothing else can name it.

```csharp
public static System.Threading.Tasks.Task<string?> PostJsonAsync<T>(this System.Net.Http.HttpClient? httpClient, string? requestUri, T value, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Type parameters

<a name='DiGi.GIS.WebAPI.UI.Query.PostJsonAsync_T_(thisSystem.Net.Http.HttpClient,string,T,System.Threading.CancellationToken).T'></a>

`T`

The type of the request body\.
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.PostJsonAsync_T_(thisSystem.Net.Http.HttpClient,string,T,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.PostJsonAsync_T_(thisSystem.Net.Http.HttpClient,string,T,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The GIS Web API URL to post to\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.PostJsonAsync_T_(thisSystem.Net.Http.HttpClient,string,T,System.Threading.CancellationToken).value'></a>

`value` [T](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.PostJsonAsync_T_(thisSystem.Net.Http.HttpClient,string,T,System.Threading.CancellationToken).T 'DiGi\.GIS\.WebAPI\.UI\.Query\.PostJsonAsync\<T\>\(this System\.Net\.Http\.HttpClient, string, T, System\.Threading\.CancellationToken\)\.T')

The request body, serialized as JSON\.

<a name='DiGi.GIS.WebAPI.UI.Query.PostJsonAsync_T_(thisSystem.Net.Http.HttpClient,string,T,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The response body, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there is none\.

<a name='DiGi.GIS.WebAPI.UI.Query.QueuedCount(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue)'></a>

## Query\.QueuedCount\(this SolarJobQueue\) Method

Gets the number of background solar radiation jobs waiting in the queue: queued and not cancelled, not counting the one running\. This is the count [SolarJobQueueLengthMax](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.SolarJobQueueLengthMax 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.SolarJobQueueLengthMax') limits\.

```csharp
public static int QueuedCount(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.QueuedCount(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue of jobs\.

#### Returns
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')  
The number of waiting jobs; 0 for a null queue\.

<a name='DiGi.GIS.WebAPI.UI.Query.QueuePosition(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid)'></a>

## Query\.QueuePosition\(this SolarJobQueue, Guid\) Method

Gets the place of a background solar radiation job in the queue: 1 for the next job to run, 2 for the one after it, and so on; 0 for the running job\.

The job at place 1 may still be waiting for the solve gate, held by a synchronous request.

```csharp
public static System.Nullable<int> QueuePosition(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue, System.Guid id);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.QueuePosition(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue of jobs\.

<a name='DiGi.GIS.WebAPI.UI.Query.QueuePosition(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The unique identifier of the job\.

#### Returns
[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')  
The place of the job, or null when it is finished, cancelled, unknown or expired\.

<a name='DiGi.GIS.WebAPI.UI.Query.RelayUpstream(DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse)'></a>

## Query\.RelayUpstream\(WebAPIResponse\) Method

Maps the relayed outcome of a status\-preserving relay onto the page's contract: an empty result \(the upstream 404\) stays the 204 the page reads as "no data"; a 200 with a body passes through byte\-identical; an answered failure is a 502; a service that answered nothing at all is a 503\.

One implementation for every verbatim relay in this application — the Typology value loads, the county-parts relay and the area search — so the controllers call this rather than each spelling the same mapping (Coding - WebAPI Contracts, section 3).

A refusal is never a 400: the caller asked nothing wrong, and blaming it would turn a service fault into a visitor error (issue #40).

```csharp
public static Microsoft.AspNetCore.Mvc.IActionResult RelayUpstream(DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse? webAPIResponse);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.RelayUpstream(DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse).webAPIResponse'></a>

`webAPIResponse` [WebAPIResponse](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse 'DiGi\.GIS\.WebAPI\.UI\.Classes\.WebAPIResponse')

The relayed response\. This value can be null\.

#### Returns
[Microsoft\.AspNetCore\.Mvc\.IActionResult](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.iactionresult 'Microsoft\.AspNetCore\.Mvc\.IActionResult')  
The result to answer with\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,System.Threading.CancellationToken)'></a>

## Query\.ResponseAsync\(this HttpClient, HttpMethod, string, string, CancellationToken\) Method

Asynchronously relays a request carrying no body to a Web API, and reads back the status it answered with together with the body it returned\.

The status-preserving counterpart of [JsonAsync\(this HttpClient, string, CancellationToken\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.JsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken) 'DiGi\.GIS\.WebAPI\.UI\.Query\.JsonAsync\(this System\.Net\.Http\.HttpClient, string, System\.Threading\.CancellationToken\)'): where that helper collapses every failure into [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') so the rest of a page assembled from several independent requests can stand, this one reports the status the service answered with, so a caller whose outcome must name the cause - the authentication relays, and the typology value relays (issue #40) - can tell a refusal from an absence. See [WebAPIResponse](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse 'DiGi\.GIS\.WebAPI\.UI\.Classes\.WebAPIResponse') for why absence and refusal must not be the same answer.

[null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') is still returned for the failures that carry no status at all: no client, no URL, the service unreachable, or the caller cancelling. Those are the cases where nothing was answered, as opposed to something being refused.

The token is attached as `Authorization: Bearer` when one is given, and omitted entirely when it is not, so the same method serves an anonymous sign-in and an authenticated read.

```csharp
public static System.Threading.Tasks.Task<DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse?> ResponseAsync(this System.Net.Http.HttpClient? httpClient, System.Net.Http.HttpMethod? httpMethod, string? requestUri, string? bearerToken, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,System.Threading.CancellationToken).httpMethod'></a>

`httpMethod` [System\.Net\.Http\.HttpMethod](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpmethod 'System\.Net\.Http\.HttpMethod')

The HTTP method to use\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The Web API URL to relay to\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,System.Threading.CancellationToken).bearerToken'></a>

`bearerToken` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The session token to present, or null to make the request anonymously\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[WebAPIResponse](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse 'DiGi\.GIS\.WebAPI\.UI\.Classes\.WebAPIResponse')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The status and body the Web API answered with, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when it answered nothing at all\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken)'></a>

## Query\.ResponseAsync\<T\>\(this HttpClient, HttpMethod, string, string, T, CancellationToken\) Method

Asynchronously relays a request carrying a JSON body to a Web API, and reads back the status it answered with together with the body it returned\.

Behaves exactly as the overload above; see it for how failures are reported.

The body is serialized as the declared type [T](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).T 'DiGi\.GIS\.WebAPI\.UI\.Query\.ResponseAsync\<T\>\(this System\.Net\.Http\.HttpClient, System\.Net\.Http\.HttpMethod, string, string, T, System\.Threading\.CancellationToken\)\.T'), so call this with the concrete type rather than through a variable typed as [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') - the latter serializes as an empty object without complaining.

```csharp
public static System.Threading.Tasks.Task<DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse?> ResponseAsync<T>(this System.Net.Http.HttpClient? httpClient, System.Net.Http.HttpMethod? httpMethod, string? requestUri, string? bearerToken, T? value, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Type parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).T'></a>

`T`

The type of the request body\.
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).httpMethod'></a>

`httpMethod` [System\.Net\.Http\.HttpMethod](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpmethod 'System\.Net\.Http\.HttpMethod')

The HTTP method to use\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The Web API URL to relay to\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).bearerToken'></a>

`bearerToken` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The session token to present, or null to make the request anonymously\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).value'></a>

`value` [T](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).T 'DiGi\.GIS\.WebAPI\.UI\.Query\.ResponseAsync\<T\>\(this System\.Net\.Http\.HttpClient, System\.Net\.Http\.HttpMethod, string, string, T, System\.Threading\.CancellationToken\)\.T')

The request body, serialized as JSON\. A null value sends no body at all\.

<a name='DiGi.GIS.WebAPI.UI.Query.ResponseAsync_T_(thisSystem.Net.Http.HttpClient,System.Net.Http.HttpMethod,string,string,T,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[WebAPIResponse](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.WebAPIResponse 'DiGi\.GIS\.WebAPI\.UI\.Classes\.WebAPIResponse')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The status and body the Web API answered with, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when it answered nothing at all\.

<a name='DiGi.GIS.WebAPI.UI.Query.SolarIrradiationColor(double)'></a>

## Query\.SolarIrradiationColor\(double\) Method

Maps an annual irradiation to the colour the solar radiation viewer paints a surface with, on a fixed ramp from 0 \(dark blue\) through pale yellow to [SolarIrradiationScaleMax](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.SolarIrradiationScaleMax 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.SolarIrradiationScaleMax') \(dark red\)\.

The ramp is fixed rather than fitted to each building, so two buildings read the same colour for the same irradiation. Values outside the range take the end colours, and a value that is not finite takes the bottom one. The same ramp draws the viewer's legend, so the two cannot drift apart.

```csharp
public static DiGi.Core.Classes.Color SolarIrradiationColor(double irradiation);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.SolarIrradiationColor(double).irradiation'></a>

`irradiation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The annual irradiation, in kWh/m² per year\.

#### Returns
[DiGi\.Core\.Classes\.Color](https://learn.microsoft.com/en-us/dotnet/api/digi.core.classes.color 'DiGi\.Core\.Classes\.Color')  
The opaque colour of the irradiation\.

<a name='DiGi.GIS.WebAPI.UI.Query.SolarJob(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid)'></a>

## Query\.SolarJob\(this SolarJobQueue, Guid\) Method

Gets a background solar radiation job by its identifier, after removing the expired jobs\.

The job's state keeps changing while its consumer runs it; read a consistent view of it through [SolarJobViewModel\(this SolarJobQueue, Guid\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Create.SolarJobViewModel(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid) 'DiGi\.GIS\.WebAPI\.UI\.Create\.SolarJobViewModel\(this DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue, System\.Guid\)'). Its building, neighbours and results do not change once it has completed.

```csharp
public static DiGi.GIS.WebAPI.UI.Classes.SolarJob? SolarJob(this DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue? solarJobQueue, System.Guid id);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.SolarJob(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).solarJobQueue'></a>

`solarJobQueue` [SolarJobQueue](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJobQueue 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJobQueue')

The queue of jobs\.

<a name='DiGi.GIS.WebAPI.UI.Query.SolarJob(thisDiGi.GIS.WebAPI.UI.Classes.SolarJobQueue,System.Guid).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The unique identifier of the job\.

#### Returns
[SolarJob](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.SolarJob 'DiGi\.GIS\.WebAPI\.UI\.Classes\.SolarJob')  
The job, or null when it is unknown or has expired\.

<a name='DiGi.GIS.WebAPI.UI.Query.SolarReceiverNormals(thisDiGi.Analytical.Building.Classes.BuildingModel)'></a>

## Query\.SolarReceiverNormals\(this BuildingModel\) Method

Collects the receiving surfaces of a solar radiation calculation \- the external walls and roofs of a building \- with the outward unit normal of each\.

A component's stored normal is its drawing orientation, not the outward one, while the irradiance of a surface depends on which way it faces: with a stored normal pointing into the building, a north wall would receive the south wall's beam. The outward normals are therefore taken from [DiGi\.Analytical\.Building\.Classes\.BuildingModel\.GetExternalShell\(System\.Nullable\{DiGi\.Geometry\.Core\.Enums\.Side\},System\.Nullable\{DiGi\.Geometry\.Core\.Enums\.Orientation\},System\.Nullable\{DiGi\.Geometry\.Core\.Enums\.Orientation\},System\.Double\)](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel.getexternalshell#digi-analytical-building-classes-buildingmodel-getexternalshell(system-nullable{digi-geometry-core-enums-side}-system-nullable{digi-geometry-core-enums-orientation}-system-nullable{digi-geometry-core-enums-orientation}-system-double) 'DiGi\.Analytical\.Building\.Classes\.BuildingModel\.GetExternalShell\(System\.Nullable\{DiGi\.Geometry\.Core\.Enums\.Side\},System\.Nullable\{DiGi\.Geometry\.Core\.Enums\.Orientation\},System\.Nullable\{DiGi\.Geometry\.Core\.Enums\.Orientation\},System\.Double\)') with [DiGi\.Geometry\.Core\.Enums\.Side\.External](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.core.enums.side.external 'DiGi\.Geometry\.Core\.Enums\.Side\.External'), whose faces are oriented over the whole envelope.

Floors are excluded because the ground floor faces the soil. Internal partitions are not part of the envelope and are excluded with them.

```csharp
public static System.Collections.Generic.Dictionary<string,DiGi.Geometry.Spatial.Classes.Vector3D>? SolarReceiverNormals(this DiGi.Analytical.Building.Classes.BuildingModel? buildingModel);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.SolarReceiverNormals(thisDiGi.Analytical.Building.Classes.BuildingModel).buildingModel'></a>

`buildingModel` [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')

The building model\. This value can be null\.

#### Returns
[System\.Collections\.Generic\.Dictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[DiGi\.Geometry\.Spatial\.Classes\.Vector3D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.spatial.classes.vector3d 'DiGi\.Geometry\.Spatial\.Classes\.Vector3D')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')  
The outward unit normal of each receiving surface, keyed by the [DiGi\.Core\.Classes\.GuidReference](https://learn.microsoft.com/en-us/dotnet/api/digi.core.classes.guidreference 'DiGi\.Core\.Classes\.GuidReference') string of its component \- the string `ToSolar` writes to the shading element \- or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the model has no external envelope \(no space relation, fewer than four external faces, or a component with more than one geometry\)\. A degenerate model, such as a sliver footprint with walls and no roof or floor, is answered with [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='DiGi.GIS.WebAPI.UI.Query.SolarReferenceDateTime(thisSystem.DateTime)'></a>

## Query\.SolarReferenceDateTime\(this DateTime\) Method

Maps the time stamp of an EPW record to the instant the solar radiation calculation samples the sun at: the middle of the hour the record covers, in [SolarReferenceYear](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.SolarReferenceYear 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.SolarReferenceYear')\.

An EPW record is stamped with the end of its hour (`EPW.Convert.ToSystem_DateTime`: hour 1 is 01:00) and its radiation is the integral over the hour before, so the sun is sampled 30 minutes earlier. The time is local standard time, the fixed offset of the shading model, so no daylight saving shift applies.

Typical meteorological years mix calendar years month by month, and hour 24 of 31 December rolls into 1 January of the next year; moving the mid-hour instant into one fixed non-leap year keeps the series monotonic and one hour per record. 31 December 24:00 therefore maps to 31 December 23:30 of the reference year.

```csharp
public static System.Nullable<System.DateTime> SolarReferenceDateTime(this System.DateTime dateTime);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.SolarReferenceDateTime(thisSystem.DateTime).dateTime'></a>

`dateTime` [System\.DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime 'System\.DateTime')

The hour\-ending time stamp of the EPW record\.

#### Returns
[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime 'System\.DateTime')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')  
The mid\-hour instant in the reference year, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') for an hour on 29 February, which a non\-leap year does not have\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisDiGi.Analytical.Building.Classes.BuildingModel,double,double)'></a>

## Query\.TerrainCircle\(this BuildingModel, double, double\) Method

Calculates the dynamic terrain coverage circle encompassing the specified [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel') with appropriate margin padding\.

```csharp
public static DiGi.Geometry.Planar.Classes.Circle2D? TerrainCircle(this DiGi.Analytical.Building.Classes.BuildingModel? buildingModel, double padding=50.0, double minimumRadius=100.0);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisDiGi.Analytical.Building.Classes.BuildingModel,double,double).buildingModel'></a>

`buildingModel` [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')

The building model to calculate terrain coverage for\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisDiGi.Analytical.Building.Classes.BuildingModel,double,double).padding'></a>

`padding` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The margin in meters extending beyond the building bounding envelope\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisDiGi.Analytical.Building.Classes.BuildingModel,double,double).minimumRadius'></a>

`minimumRadius` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The minimum allowable terrain radius in meters\.

#### Returns
[DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')  
A [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D') centered on the building bounding centroid with expanded radius, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if the building model or its bounds are invalid\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisSystem.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double)'></a>

## Query\.TerrainCircle\(this IEnumerable\<BuildingModel\>, Circle2D, double, double\) Method

Calculates the dynamic terrain coverage circle encompassing a collection of [DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel') instances, optionally anchoring to a search circle\.

```csharp
public static DiGi.Geometry.Planar.Classes.Circle2D? TerrainCircle(this System.Collections.Generic.IEnumerable<DiGi.Analytical.Building.Classes.BuildingModel>? buildingModels, DiGi.Geometry.Planar.Classes.Circle2D? searchCircle=null, double padding=50.0, double minimumRadius=100.0);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisSystem.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).buildingModels'></a>

`buildingModels` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.Analytical\.Building\.Classes\.BuildingModel](https://learn.microsoft.com/en-us/dotnet/api/digi.analytical.building.classes.buildingmodel 'DiGi\.Analytical\.Building\.Classes\.BuildingModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The collection of building models to calculate terrain coverage for\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisSystem.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).searchCircle'></a>

`searchCircle` [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')

The original search area circle\. When provided, its center is used as the terrain circle anchor\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisSystem.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).padding'></a>

`padding` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The margin in meters extending beyond the furthest building corner\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainCircle(thisSystem.Collections.Generic.IEnumerable_DiGi.Analytical.Building.Classes.BuildingModel_,DiGi.Geometry.Planar.Classes.Circle2D,double,double).minimumRadius'></a>

`minimumRadius` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The minimum allowable terrain radius in meters\.

#### Returns
[DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')  
A [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D') encompassing all building footprints and search area, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') if no valid geometry is available\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainJsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken)'></a>

## Query\.TerrainJsonAsync\(this HttpClient, string, CancellationToken\) Method

Asynchronously reads a GIS Web API terrain service response body\.

Terrain is optional by contract, so every way of not getting a body collapses into [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'): the area holds no stored elevation points (404), the terrain store cannot be queried (500 - the elevation table does not exist in every environment yet), the service is unreachable, or the request timed out. A caller that only wants terrain when it exists cannot be broken by any of them, and no scene loading terrain alongside other objects loses those objects because of it. The price is that "no terrain here" and "terrain service down" are indistinguishable to the caller; the terrain service logs which one it was.

The wait is bounded by [TerrainRequestTimeout](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.TerrainRequestTimeout 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.TerrainRequestTimeout') rather than by the 100 second [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient') default, so a stalled terrain query cannot hold a page request open.

```csharp
public static System.Threading.Tasks.Task<string?> TerrainJsonAsync(this System.Net.Http.HttpClient? httpClient, string? requestUri, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainJsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).httpClient'></a>

`httpClient` [System\.Net\.Http\.HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient 'System\.Net\.Http\.HttpClient')

The HTTP client used for the request\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainJsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).requestUri'></a>

`requestUri` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The terrain service URL to read, as built by [TerrainRequestUri\(this Circle2D, Nullable&lt;double&gt;\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.Circle2D,System.Nullable_double_) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainRequestUri\(this DiGi\.Geometry\.Planar\.Classes\.Circle2D, System\.Nullable\<double\>\)')\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainJsonAsync(thisSystem.Net.Http.HttpClient,string,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A cancellation token that can be used by the caller to cancel the asynchronous operation\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
The response body, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when there is none\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryBoundingBox(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,double,double)'></a>

## Query\.TerrainQueryBoundingBox\(this BoundingBox2D, double, double\) Method

Sizes the axis aligned rectangle to ask the GIS Web API terrain service for so that the surface it answers contains the given display rectangle\.

Every side is moved outwards by the clip [buffer](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainQueryBoundingBox(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).buffer 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainQueryBoundingBox\(this DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D, double, double\)\.buffer') plus one lattice diagonal of the coarsest lattice in use, for the reason given on [TerrainQueryCircle\(this Circle2D, double, double, double\)](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double) 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainQueryCircle\(this DiGi\.Geometry\.Planar\.Classes\.Circle2D, double, double, double\)'). The ceiling on how large an area may be requested belongs to the terrain service and is not applied here.

```csharp
public static DiGi.Geometry.Planar.Classes.BoundingBox2D? TerrainQueryBoundingBox(this DiGi.Geometry.Planar.Classes.BoundingBox2D? boundingBox2D, double buffer=15.0, double latticeStep=100.0);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryBoundingBox(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).boundingBox2D'></a>

`boundingBox2D` [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')

The rectangle the surface is displayed and clipped to, in PL\-1992 \(EPSG:2180\) metres\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryBoundingBox(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).buffer'></a>

`buffer` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The clip margin in metres added beyond the display boundary\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryBoundingBox(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,double,double).latticeStep'></a>

`latticeStep` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The coarsest lattice step in metres the stored elevation points may be sampled on; the query grows by its diagonal\.

#### Returns
[DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')  
The rectangle to request, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the display rectangle cannot be requested\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double)'></a>

## Query\.TerrainQueryCircle\(this Circle2D, double, double, double\) Method

Sizes the circle to ask the GIS Web API terrain service for so that the surface it answers contains the given display circle\.

The service triangulates only the stored lattice points inside the query circle, so its surface stops short of the query radius by up to one lattice diagonal (see [TerrainLatticeStepMax](DiGi.GIS.WebAPI.UI.Constants.md#DiGi.GIS.WebAPI.UI.Constants.Default.TerrainLatticeStepMax 'DiGi\.GIS\.WebAPI\.UI\.Constants\.Default\.TerrainLatticeStepMax')). The query is therefore grown by that diagonal for the coarsest lattice in use, plus the clip [buffer](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double).buffer 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainQueryCircle\(this DiGi\.Geometry\.Planar\.Classes\.Circle2D, double, double, double\)\.buffer'), and the result is guaranteed to cover the display circle whenever [maximumRadius](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double).maximumRadius 'DiGi\.GIS\.WebAPI\.UI\.Query\.TerrainQueryCircle\(this DiGi\.Geometry\.Planar\.Classes\.Circle2D, double, double, double\)\.maximumRadius') leaves room for the full extension. Where it does not - a display circle within the extension of the service's cap - the query is as large as the service admits, which is still the larger of the two sides to err on.

```csharp
public static DiGi.Geometry.Planar.Classes.Circle2D? TerrainQueryCircle(this DiGi.Geometry.Planar.Classes.Circle2D? circle2D, double buffer=15.0, double latticeStep=100.0, double maximumRadius=2000.0);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double).circle2D'></a>

`circle2D` [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')

The circle the surface is displayed and clipped to, in PL\-1992 \(EPSG:2180\) metres\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double).buffer'></a>

`buffer` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The clip margin in metres added beyond the display boundary\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double).latticeStep'></a>

`latticeStep` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The coarsest lattice step in metres the stored elevation points may be sampled on; the query grows by its diagonal\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainQueryCircle(thisDiGi.Geometry.Planar.Classes.Circle2D,double,double,double).maximumRadius'></a>

`maximumRadius` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The largest radius the terrain service accepts; both the display radius and the query radius are capped by it\.

#### Returns
[DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')  
The circle to request, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the display circle cannot be requested\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,System.Nullable_double_)'></a>

## Query\.TerrainRequestUri\(this BoundingBox2D, Nullable\<double\>\) Method

Builds the GIS Web API terrain service URL for an axis aligned rectangular area\.

The corners are checked only for being usable numbers: the ceiling on how large an area may be asked for belongs to the terrain service, which rejects an oversized request itself.

An omitted tolerance is left out of the URL entirely rather than sent as a value of this application's choosing, so the terrain service applies its own default.

```csharp
public static string? TerrainRequestUri(this DiGi.Geometry.Planar.Classes.BoundingBox2D? boundingBox2D, System.Nullable<double> tolerance=null);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,System.Nullable_double_).boundingBox2D'></a>

`boundingBox2D` [DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.boundingbox2d 'DiGi\.Geometry\.Planar\.Classes\.BoundingBox2D')

The area to request the terrain surface for, in PL\-1992 \(EPSG:2180\) metres\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.BoundingBox2D,System.Nullable_double_).tolerance'></a>

`tolerance` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

An optional tolerance for the spatial query, in metres\.

#### Returns
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The terrain service URL, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the area cannot be requested\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.Circle2D,System.Nullable_double_)'></a>

## Query\.TerrainRequestUri\(this Circle2D, Nullable\<double\>\) Method

Builds the GIS Web API terrain service URL for a circular area\.

The radius is checked only for being a usable number: the ceiling on how large an area may be asked for belongs to the terrain service, which rejects an oversized request itself.

An omitted tolerance is left out of the URL entirely rather than sent as a value of this application's choosing, so the terrain service applies its own default.

```csharp
public static string? TerrainRequestUri(this DiGi.Geometry.Planar.Classes.Circle2D? circle2D, System.Nullable<double> tolerance=null);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.Circle2D,System.Nullable_double_).circle2D'></a>

`circle2D` [DiGi\.Geometry\.Planar\.Classes\.Circle2D](https://learn.microsoft.com/en-us/dotnet/api/digi.geometry.planar.classes.circle2d 'DiGi\.Geometry\.Planar\.Classes\.Circle2D')

The area to request the terrain surface for, in PL\-1992 \(EPSG:2180\) metres\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TerrainRequestUri(thisDiGi.Geometry.Planar.Classes.Circle2D,System.Nullable_double_).tolerance'></a>

`tolerance` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

An optional tolerance for the spatial query, in metres\.

#### Returns
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The terrain service URL, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the area cannot be requested\.

<a name='DiGi.GIS.WebAPI.UI.Query.TokenString(thisstring)'></a>

## Query\.TokenString\(this string\) Method

Reads the session token out of the body a login or refresh answered with\.

The user authentication service returns an anonymous object for both, which ASP.NET Core serializes camelCase, so the property is matched case-insensitively rather than against the spelling either side happens to use today.

A body that is missing, is not an object, or carries no usable token collapses to [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'): to this application "no token" and "a body that made no sense" are the same failure to sign in, and neither is worth telling the visitor apart.

```csharp
public static string? TokenString(this string? json);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TokenString(thisstring).json'></a>

`json` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The response body to read\. This value can be null\.

#### Returns
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The session token, or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null') when the body carries none\.

<a name='DiGi.GIS.WebAPI.UI.Query.TryConvertValue(object,DiGi.Core.Enums.DataType,object)'></a>

## Query\.TryConvertValue\(object, DataType, object\) Method

Attempts to convert a value of a Typology definition row to the CLR type of its column\.

A value bound from a request body is a [System\.Text\.Json\.JsonElement](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonelement 'System\.Text\.Json\.JsonElement'), which `Core.Query.TryConvert(object, out object, DataType)` does not unwrap, so this dispatches to the [System\.Text\.Json\.JsonElement](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonelement 'System\.Text\.Json\.JsonElement') overload first. A JSON null and a CLR null both convert to [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'), the NULL bucket of a unique-value rule; a column whose [dataType](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TryConvertValue(object,DiGi.Core.Enums.DataType,object).dataType 'DiGi\.GIS\.WebAPI\.UI\.Query\.TryConvertValue\(object, DiGi\.Core\.Enums\.DataType, object\)\.dataType') is [DiGi\.Core\.Enums\.DataType\.Undefined](https://learn.microsoft.com/en-us/dotnet/api/digi.core.enums.datatype.undefined 'DiGi\.Core\.Enums\.DataType\.Undefined') converts nothing.

```csharp
public static bool TryConvertValue(object? value, DiGi.Core.Enums.DataType dataType, out object? result);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TryConvertValue(object,DiGi.Core.Enums.DataType,object).value'></a>

`value` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The value to convert: a CLR primitive, a [System\.Text\.Json\.JsonElement](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonelement 'System\.Text\.Json\.JsonElement') or null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TryConvertValue(object,DiGi.Core.Enums.DataType,object).dataType'></a>

`dataType` [DiGi\.Core\.Enums\.DataType](https://learn.microsoft.com/en-us/dotnet/api/digi.core.enums.datatype 'DiGi\.Core\.Enums\.DataType')

The data type of the column the value belongs to\.

<a name='DiGi.GIS.WebAPI.UI.Query.TryConvertValue(object,DiGi.Core.Enums.DataType,object).result'></a>

`result` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

When this method returns, the converted value, or null for a null input or a failed conversion\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') when the value converts, or is null; otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool')\.

<a name='DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_)'></a>

## Query\.TypologyDefinitionErrors\(this TypologyDefinitionParameter, IEnumerable\<Column\>\) Method

Lists everything that stops a Typology definition page state from becoming a document\.

Every level must name a column of [columns](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).columns 'DiGi\.GIS\.WebAPI\.UI\.Query\.TypologyDefinitionErrors\(this DiGi\.GIS\.WebAPI\.UI\.Classes\.TypologyDefinitionParameter, System\.Collections\.Generic\.IEnumerable\<DiGi\.PostgreSQL\.Table\.Classes\.Column\>\)\.columns') exactly once and carry a rule type the column admits: `VisualIntegerRangeFilterRule` needs an integer column, `VisualDoubleRangeFilterRule` a floating point one (the split `typology.js` makes), `VisualUniqueValueFilterRule` any column. Range rows need both bounds (whole numbers on an integer rule), an ascending order that does not overlap - a row may start exactly where the previous one ends, since the solver hands that value to the later range (`[min, max)`), but the rows are keyed by their minimum, so two rows sharing a minimum would silently replace each other in the rule - and a parseable color; unique-value rows need a value the column type admits, listed once, and a parseable color. The rule kind is never inferred from the column: a numeric column may be classified by unique value.

Messages name the level and the row so the page can show them as they are.

```csharp
public static System.Collections.Generic.List<string> TypologyDefinitionErrors(this DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter? typologyDefinitionParameter, System.Collections.Generic.IEnumerable<DiGi.PostgreSQL.Table.Classes.Column>? columns);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).typologyDefinitionParameter'></a>

`typologyDefinitionParameter` [TypologyDefinitionParameter](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter 'DiGi\.GIS\.WebAPI\.UI\.Classes\.TypologyDefinitionParameter')

The page state to check\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).columns'></a>

`columns` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The live column catalog of the building data table\. This value can be null\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
The errors, empty when the page state is valid\.

<a name='DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_)'></a>

## Query\.TypologyDefinitionErrors\(this VisualColumnTypologyFilter\<Column\>, IEnumerable\<Column\>\) Method

Lists everything that stops a Typology definition document from being loaded into the page\.

Beyond the checks of the page state overload, a document may carry what the page cannot show: a level whose column is not in [columns](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).columns 'DiGi\.GIS\.WebAPI\.UI\.Query\.TypologyDefinitionErrors\(this DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter\<DiGi\.Core\.IO\.Table\.Classes\.Column\>, System\.Collections\.Generic\.IEnumerable\<DiGi\.PostgreSQL\.Table\.Classes\.Column\>\)\.columns') (resolved by `Core.IO.Query.UniqueId`, the slug of the column name, exactly as the solver resolves it), a rule class the page has no editor for, a range without a color, an appearance filed under a key that matches no range (the orphan a client spelling the key itself would produce), an appearance carrying no color, or a unique-value key the column type cannot hold. The rule keeps its ranges sorted by minimum but rejects no overlap, so the overlap check is repeated here; two ranges meeting at one value are not an overlap, the solver hands the value to the upper range. A chain linking back on itself is refused.

```csharp
public static System.Collections.Generic.List<string> TypologyDefinitionErrors(this DiGi.Typology.Visual.Classes.VisualColumnTypologyFilter<DiGi.Core.IO.Table.Classes.Column>? visualColumnTypologyFilter, System.Collections.Generic.IEnumerable<DiGi.PostgreSQL.Table.Classes.Column>? columns);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).visualColumnTypologyFilter'></a>

`visualColumnTypologyFilter` [DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter&lt;](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualcolumntypologyfilter-1 'DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter\`1')[DiGi\.Core\.IO\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.core.io.table.classes.column 'DiGi\.Core\.IO\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/digi.typology.visual.classes.visualcolumntypologyfilter-1 'DiGi\.Typology\.Visual\.Classes\.VisualColumnTypologyFilter\`1')

The root of the document chain\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TypologyDefinitionErrors(thisDiGi.Typology.Visual.Classes.VisualColumnTypologyFilter_DiGi.Core.IO.Table.Classes.Column_,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_).columns'></a>

`columns` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The live column catalog of the building data table\. This value can be null\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
The errors, empty when the document can be shown by the page\.

<a name='DiGi.GIS.WebAPI.UI.Query.TypologySolveColumnUniqueIds(DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_,bool)'></a>

## Query\.TypologySolveColumnUniqueIds\(TypologyDefinitionParameter, IEnumerable\<Column\>, bool\) Method

Lists the building data columns a Typology solve projects, by unique identifier: the definition's chain columns, then the built\-in columns the solve and the view read\.

Every level of the definition names its column by the catalog's unique identifier, so the chain contributes its levels' identifiers in chain order, once each. The reference column is always added: it names the buildings the solve files into buckets, and it is the keyset cursor that pages a part. The database identifier is added for the details and 3D viewer links the view offers per building. With [clip](DiGi.GIS.WebAPI.UI.md#DiGi.GIS.WebAPI.UI.Query.TypologySolveColumnUniqueIds(DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_,bool).clip 'DiGi\.GIS\.WebAPI\.UI\.Query\.TypologySolveColumnUniqueIds\(DiGi\.GIS\.WebAPI\.UI\.Classes\.TypologyDefinitionParameter, System\.Collections\.Generic\.IEnumerable\<DiGi\.PostgreSQL\.Table\.Classes\.Column\>, bool\)\.clip') set, the internal point columns are added too, because a municipality or subdivision is cut out of its county's rows by each row's internal point. The county part column is never asked for - the upstream projects it on its own.

Only identifiers the catalog lists are asked for: an identifier the upstream does not know would be a projection the fetch cannot honour, and a catalog missing a built-in column simply leaves the view without what that column carries (an identifier of 0, no clip).

```csharp
public static System.Collections.Generic.List<string> TypologySolveColumnUniqueIds(DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter? typologyDefinitionParameter, System.Collections.Generic.IEnumerable<DiGi.PostgreSQL.Table.Classes.Column>? columns, bool clip);
```
#### Parameters

<a name='DiGi.GIS.WebAPI.UI.Query.TypologySolveColumnUniqueIds(DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_,bool).typologyDefinitionParameter'></a>

`typologyDefinitionParameter` [TypologyDefinitionParameter](DiGi.GIS.WebAPI.UI.Classes.md#DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter 'DiGi\.GIS\.WebAPI\.UI\.Classes\.TypologyDefinitionParameter')

The definition to solve, as the page holds it\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TypologySolveColumnUniqueIds(DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_,bool).columns'></a>

`columns` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[DiGi\.PostgreSQL\.Table\.Classes\.Column](https://learn.microsoft.com/en-us/dotnet/api/digi.postgresql.table.classes.column 'DiGi\.PostgreSQL\.Table\.Classes\.Column')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The live column catalog of the building data table\. This value can be null\.

<a name='DiGi.GIS.WebAPI.UI.Query.TypologySolveColumnUniqueIds(DiGi.GIS.WebAPI.UI.Classes.TypologyDefinitionParameter,System.Collections.Generic.IEnumerable_DiGi.PostgreSQL.Table.Classes.Column_,bool).clip'></a>

`clip` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

A value indicating whether the rows are clipped to an area boundary, which needs the internal point columns\.

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
The unique identifiers to project, in chain order followed by the built\-in columns; empty when the definition or the catalog is null\.