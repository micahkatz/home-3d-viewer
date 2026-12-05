# Home 3D Viewer

A small, static, interactive 3D house viewer. Orbit, pan and zoom, switch between floors, edit the furniture layout, measure, cut walls away, explode the floors, and export the model for printing, CAD and BIM.

## Use it

- Open `index.html` directly in a browser (works from `file://`), or
- Host the folder on any static host such as GitHub Pages (all paths are relative, so a subpath is fine).

Everything is inlined in `index.html`: the 3D model, the viewer code (three.js) and the font. There are no network requests. Settings and the furniture layout are kept in the browser's local storage.

## Features

- **Look around**: orbit, pan, zoom, floor switch, aerial and top-down views, outdoor and furniture toggles, room hover and focus.
- **Furniture** (`L`): every piece is listed by floor and room. Hide, show, drag, rotate, duplicate or delete pieces, add copies from the model, and add resizable blocks. Layouts autosave, can be reset, and can be exported and imported as a small JSON file. Undo is offered after destructive changes.
- **Measure** (`M`): click two points to get a distance. Points snap to corners, then edges, then faces. Chain mode keeps measuring and shows a total. Click a label to delete it. Moving furniture shows clearance to the nearest walls.
- **Dimensions** (`I`): shows each room's name, approximate width and depth, and area.
- **View** (`V`): wall cutaway height, exploded floors, room labels, day or night, and units (ft-in, ft, m, mm). Reset restores the defaults.
- **Export** (`X`): see below.

## Controls

| Action | Mouse | Touch | Key |
| --- | --- | --- | --- |
| Rotate | Drag | One finger | |
| Pan | Right-drag | Two fingers | |
| Zoom | Scroll | Pinch | |
| Room info | Hover or click | Tap | |
| Focus a room | Double-click | Double-tap | |
| All floors / Floor 1 / Floor 2 | Segmented control | | `0` / `1` / `2` |
| Aerial / Top-down / Reset view | Icon buttons | | `A` / `T` / `R` |
| Outdoor / Furniture | Icon toggles | | `O` / `F` |
| Furniture drawer | Rail button | | `L` |
| Measure / Dimensions | Rail buttons | | `M` / `I` |
| View settings / Export | Rail buttons | | `V` / `X` |
| Rotate, duplicate, delete the selected piece | Selection bar | | `R` (`Shift+R` reverses) / `D` / `Delete` |
| Finish a measuring chain, then leave measuring | | | `Enter` or `Esc`, then `Esc` |

## Export

Open the Export popover, pick a scope, then click a format. Files download straight from the page, named `home-3d-<scope>.<ext>`, where the scope is `house`, `floor1`, `floor2`, `furniture` or `no-furniture`. Exports follow the live furniture layout (moved, added and hidden pieces) and ignore the exploded view.

| Format | Contents | Units and axes |
| --- | --- | --- |
| STL | Binary mesh | mm at the chosen print scale, Z up |
| 3MF | Mesh with colours, one object per element | mm at the chosen print scale, Z up |
| OBJ + MTL | Two files, one object per element, one material per colour | metres, Y up |
| PLY | Binary mesh with vertex colours | metres, Y up |
| GLB | Binary glTF with element names and kinds in extras | metres, Y up |
| glTF | Single `.gltf` with the data embedded | metres, Y up |
| USDZ | For AR viewers | metres, Y up |
| DXF | AutoCAD R12 ASCII, one `3DFACE` per triangle, room names as text. Layers `WALLS`, `FLOORS`, `FURNITURE`, `OUTDOOR`, `ROOMS`. The units (ft, m or mm) are stated in the header | chosen DXF units, Z up |
| IFC | IFC4, `IfcTriangulatedFaceSet` geometry. Walls, windows, doors, stairs, railings, roofs, slabs, spaces and furnishing elements, grouped under one building and one storey per floor. No author, organisation or owner history | metres, Z up |
| SVG | One floor plan per floor, cut at about 1.2 m, with rooms, furniture footprints and a scale bar. Dimension lines are included when the Dimensions switch is on | 1:100 at full size |
| DWG | Not available (see below) | |

All exports use flat colours. Textured materials fall back to a representative colour. The origin is the minimum corner of the exported scope.

### 3D printing

STL and 3MF use the **Print scale** setting (1:50 to 1:500, default 1:150). The popover shows the printed size and whether it fits a 180 mm bed (such as a Bambu Lab A1 mini). The whole house fits at 1:150 and not at 1:100. Thin parts such as railings and window frames will be too fine to print at small scales, and the meshes are not guaranteed to be watertight, so check them in the slicer.

### DWG and AEC

DWG is a proprietary format and cannot be written in the browser, so its button is disabled. Use DXF: it opens in AutoCAD, which can save it as DWG.

There is no `.aec` export. AEC is an industry name (Architecture, Engineering and Construction), not a file format. The open BIM route is IFC.

## Model conventions

The viewer reads a glTF binary (`.glb`) and looks for these node names (case-insensitive):

- `Floor1`, `Floor2`: top-level groups for each level. Meshes named `Floor1_*` or `Floor2_*` are the architecture and are cut by the wall cutaway.
- `Outdoor`: decks, balconies and similar (toggle).
- `Furniture`, `Furniture_*` or any node starting with `Furn_`: furniture (toggle). Nested groups are fine, and each group of meshes that moves together becomes one piece. Extras `furniture_category` set the category.
- `Room_*`: room slabs. Hover or click to highlight. Label and area come from glTF extras `room_label` and `area_sqft`.
- Names containing `_F1_` or `_F2_` assign an item to a level when it is not inside a floor group. Untagged outdoor or furniture items are assigned by height.

The model is expected in glTF's standard Y-up convention and in metres. Draco, meshopt and KTX2 compression are not supported.

## Updating the model

`index.html` is generated by a build step that sanitizes the GLB (removes the exporter `generator` string and any extras that look like file paths), bundles the code with esbuild and inlines everything. The build tooling lives outside this repository, in a folder next to it. To refresh the page with a new model, run the tool's build script with the path to the new `.glb`:

```
./build.sh path/to/house.glb
```

It writes a new `index.html` here and fails if the bundle or the model contains anything that looks like a personal name or local path. Commit the regenerated `index.html`.

## Credits

Built with [three.js](https://threejs.org/) (MIT). Typeface: Instrument Sans (SIL Open Font License).
