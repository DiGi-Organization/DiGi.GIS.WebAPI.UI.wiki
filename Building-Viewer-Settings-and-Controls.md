# Building Viewer — Settings and Controls

The **Settings** card of the 3D Building Viewer (`/buildingmodel/buildingmodelbyid?id=<id>&countyid=<countyId>`). Every row is a viewer-side toggle; none of them changes stored data.

## Settings card

| Control | Type | Effect |
|---|---|---|
| Show gizmo | checkbox | Shows or hides the orientation gizmo. |
| Show terrain | checkbox | Shows or hides the terrain. Disabled (greyed) when the view locks the terrain. |
| Show terminal | checkbox | Shows or hides the status terminal. |
| Show shade | checkbox | Turns shadows on or off. |
| Scope Box | checkbox | Enables the scope box. |
| Scope Box visible | checkbox | Shows the scope box outline. Only available while **Scope Box** is checked. |
| Show surrounding elements | checkbox | Shows the neighbouring buildings around the target building. |
| Transparency | slider, 0–1, step 0.05 | Opacity of the surrounding buildings (default 0.5). Only enabled while surroundings are shown. |
| Fog | slider, 0–1, step 0.01 | Fog density. |
| View range | slider + number box (m) | Radius around the scene centre that is displayed. Bound to the scene radius; the number box is clamped to the slider bounds. |

## Surrounding elements

- **Off at start.** Nothing is requested until the box is first checked, so the main scene loads exactly as before.
- **First check** fetches `/buildingmodel/glb/surroundingsbybuildingid?id=<id>&countyid=<countyId>` (`model/gltf-binary`). The target building is not included, so it is never drawn twice. A `radius` above the display maximum is rejected with HTTP 400.
- **Later toggles** only show or hide the loaded meshes; there is no refetch.
- **Non-selectable.** Surrounding buildings have no hover label and cannot be clicked, window-selected or crossing-selected; the Properties panel and the object count are unaffected.
- **Transparency** is applied as material opacity (`1` = opaque, `0` = invisible) with `transparent = true` and `depthWrite = false`; the slider updates it live and the target building stays opaque.
- **Failure.** If the request fails or returns an empty response, the reason is written to the status terminal and the box is unchecked again.
- **View range.** Surrounding buildings are not hidden by the View range slider (the per-building range hiding was removed in DiGi.GIS.WebAPI.UI `cc97233`).

Related: [DiGi.GIS.WebAPI.UI#65](https://github.com/ZiolkowskiJakub/DiGi.GIS.WebAPI.UI/issues/65), [DiGi.GIS.WebAPI.UI#68](https://github.com/ZiolkowskiJakub/DiGi.GIS.WebAPI.UI/issues/68).
