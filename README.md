# Home 3D Viewer

A small, static, interactive 3D house viewer. Orbit, pan and zoom, switch between levels (basement, floors 1 and 2), redesign rooms (furniture, colours, wall paint), walk through them in first person, measure, cut walls away, explode the floors, and export the model for printing, CAD and BIM.

## Use it

- Open `index.html` directly in a browser (works from `file://`), or
- Host the folder on any static host such as GitHub Pages (all paths are relative, so a subpath is fine).

Everything is inlined in `index.html`: the 3D model, the viewer code (three.js) and the font. There are no network requests. Settings, the furniture layout and saved versions are kept in the browser's local storage.

## Features

- **Look around**: orbit, pan, zoom, level switch, aerial and top-down views, outdoor and furniture toggles, room hover and focus.
- **Redesign** (`L`): the design panel. Pick a room, edit its furniture, and recolour the house. See [Redesign](#redesign).
- **Basic and Realistic views**: a plain model, or one with textured floors, materials and daylight lighting. See [Basic and Realistic views](#basic-and-realistic-views).
- **Walk** (`P`): first-person walkaround. See [First-person walk](#first-person-walk).
- **Versions**: save, apply, rename, delete, export and import named designs. See [Versions](#versions).
- **Measure** (`M`): click two points to get a distance. Points snap to corners, then edges, then faces. Chain mode keeps measuring and shows a total. Click a label to delete it. Moving furniture shows clearance to the nearest walls.
- **Dimensions** (`I`): shows each room's name, approximate width and depth, and area. Room names and areas come from the model's own `room_label` and `area_sqft` extras.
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
| All levels / Basement / Floor 1 / Floor 2 | Segmented control | | `0` / `B` / `1` / `2` |
| Aerial / Top-down / Reset view | Icon buttons | | `A` / `T` / `R` |
| Outdoor / Furniture | Icon toggles | | `O` / `F` |
| Redesign panel | Rail button or side tab | Rail button | `L` |
| Basic / Realistic view | Dock eye button | Dock eye button | |
| Walk through the house / choose a room to start in | Dock or room card button | Same | `P` / `Shift+P` |
| Measure / Dimensions | Rail buttons | | `M` / `I` |
| View settings / Export | Rail buttons | | `V` / `X` |
| Rotate, duplicate, delete the selected piece | Selection bar | Selection bar | `R` (`Shift+R` reverses) / `D` / `Delete` |
| Finish a measuring chain, then leave measuring | | | `Enter` or `Esc`, then `Esc` |

## Redesign

Open the panel with `L` or the Redesign button. On wide screens it docks on the right. On phones and narrow windows it is a bottom sheet with three heights (peek, half, full) that you drag or tap to change.

- **Rooms**: the room menu at the top lists every room by level. Focus flies the camera to the room, and Walk here starts a first-person walk in it.
- **In room**: the pieces in the selected room. Hide, show, rotate, duplicate or delete each one, or click it in the 3D view to get the selection bar (rotate, flip, exact size, snap step).
- **Furniture**: a searchable catalog with filter chips. Tap a card to add a copy to the selected room, then drag it into place. You can also add resizable blocks. Layouts autosave and can be reset, cleared, exported and imported as a small JSON file. Undo is offered after destructive changes.
- **Colors**:
  - Palettes: Original (the model's own materials), Walnut, Ochre, Avocado, Teal, Burnt Orange, Charcoal and Pearl. A palette recolours walls, wood, upholstery, rugs, cabinets, counters, floors and metal by role.
  - Wall paint: chips (such as Eggshell, Sage or Powder Blue) for the interior walls, plus a custom colour picker. Wall paint wins over the palette's wall colour.
  - Versions: see below.

Redesign changes only colours and furniture. Glass, windows, water and lights are never recoloured.

## Basic and Realistic views

The Redesign panel (and the eye button in the dock) switches between two looks:

- **Basic**: the model's flat colours and the original soft lighting. The exterior walls follow the interior wall colour (cream by default).
- **Realistic**: textured floors and materials with brighter, even daylight. Floors are modelled per room from listing photos: carpet, large tile, basket-weave parquet, concrete, vinyl, and deck boards. The exterior walls become deep red lap siding, and decks, balconies and the porch get wood and concrete textures. All textures are generated in the browser. No photos are shipped in `index.html`.

Palette and wall-paint colours are applied on top of either view (in Realistic the exterior siding keeps its own colour). Switching back to Basic restores the exact original look.

## First-person walk

Press `P` (or use Walk here on a room) to stand in a room at eye height and look around. `P`, `Esc` or the exit button leaves the walk and returns the camera to where it was.

| Action | Desktop | Touch |
| --- | --- | --- |
| Move | `W` `A` `S` `D` or arrow keys, `Shift` to run | On-screen joystick |
| Look | Mouse (the pointer is captured; `Esc` once releases it) | Drag the view |
| Turn | `Q` / `E` | Drag the view |
| Choose a room to jump to | `T` while walking (`Shift+P` to start from the picker) | Rooms button |
| Exit | `P` or `Esc` | Exit button |

Walls, furniture and floors stop you. Open doorways, stairs and landings work as you would expect. A mini map shows where you are. Other single-key shortcuts are disabled while walking.

## Versions

A version is a named snapshot of a design: the palette, the wall paint and the furniture layout. They live in the Versions tab of the panel (on desktop, the Versions strip under it).

- **Save version** stores the current design under a name (a new name is suggested).
- **Apply** (tap a card) switches the house to that design. The built-in Original card restores the model as shipped, and a dot marks unsaved changes to the applied version.
- **Rename** and **Delete** are in each card's menu.
- **Export** downloads one version as a small JSON file, and **Import** loads one back. Exported files contain only the design (palette, wall paint, layout, name, date). They contain no address, path or personal data, and import strips any text that looks like an address or file path.

## Export

Open the Export popover, pick a scope, then click a format. Files download straight from the page. Exports follow the live furniture layout (moved, added and hidden pieces) and ignore the exploded view.

**Every export is 1:1 and real size, in the model's own frame.** Nothing is re-centred or moved to a corner: the origin and the relative positions of all elements are the same as in the source model (the origin is the model's own origin, for example the west edge of the house, and not necessarily a corner). The popover's info line states the active settings and the overall width x depth x height.

Scopes: whole house, Basement, Floor 1, Floor 2, furniture only, no furniture. Levels come from the model, so a model without a basement has no Basement scope. File names are `home-3d-<scope>[-<unit>].<ext>` with the scope `whole-house`, `basement`, `floor1`, `floor2`, `furniture` or `no-furniture`.

| Format | Contents | Axes | Units (default first) |
| --- | --- | --- | --- |
| STL | Binary mesh | Z up | m, mm, ft, in |
| OBJ + MTL | Two files, one object per element named after the model node, one material per colour | Z up | m, mm, ft, in |
| PLY | Binary mesh with vertex colours | Z up | m, mm, ft, in |
| 3MF | Mesh with colours, one object per element | Z up | mm, m, ft, in |
| GLB | Binary glTF with element names, levels and kinds in extras | Y up | m (fixed) |
| glTF | Single `.gltf` with the data embedded | Y up | m (fixed) |
| USDZ | For AR viewers | Y up | m (fixed) |
| DXF | AutoCAD R12 ASCII, one `3DFACE` per triangle, room names as text, node names as extended data. Layers per level: `F0_WALLS`, `F1_WALLS`, `F2_WALLS`, `F1_FLOORS`, `F1_ROOMS` and so on, `FURNITURE_F1_<ROOM>`, `OUTDOOR` | Z up | ft, in, m, mm |
| IFC | IFC4, `IfcTriangulatedFaceSet` geometry. Walls, windows, doors, stairs, railings, roofs, slabs, spaces and furnishing elements, grouped under one building and one storey per level at its real elevation (Basement is below zero). Each `IfcSpace` has the room label as its long name and its area as a floor-area quantity. No author, organisation or owner history | Z up | m, mm, ft |
| SVG | One floor plan per level, cut at about 1.2 m above that level, with rooms, furniture footprints and a scale bar. Dimension lines are included when the Dimensions switch is on | plan | real scale 1:50, 1:100 or 1:200 (the file's paper size is true to that scale) |
| DWG | Not available (see below) | | |

The Z-up formats (STL, OBJ, PLY, 3MF, DXF, IFC) are the glTF frame rotated a quarter turn so that up is Z, the convention of CAD, BIM and slicers. It is a rotation, not a mirror: shapes and handedness are unchanged. When importing the OBJ or PLY into Blender, set Forward to Y and Up to Z in the import options so the model stands upright and keeps its orientation. GLB, glTF and USDZ keep the glTF convention (Y up, metres).

Room names in the info card, the room dimension labels, SVG plans, DXF text and the IFC long names all come from each room's `room_label` extra in the model, and are not hard-coded in the viewer. Furniture layers and IFC properties use each piece's `room` extra in the same way.

All exports use flat colours. Textured materials fall back to a representative colour.

### 3D printing

Print scale is off by default, so a printed export is also real size. It is offered only for STL and 3MF, in a collapsed section of the popover. Turn it on (1:50 to 1:500, default suggestion 1:150) to get a model in millimetres scaled for a printer, moved so its lowest corner sits at the origin. The popover shows the printed size and whether it fits a 180 mm bed (such as a Bambu Lab A1 mini). The whole house fits at 1:150 and not at 1:100. File names then end in `-mm-1to<scale>`. Thin parts such as railings and window frames will be too fine to print at small scales, and the meshes are not guaranteed to be watertight, so check them in the slicer.

### DWG and AEC

DWG is a proprietary format and cannot be written in the browser, so its button is disabled. Use DXF: it opens in AutoCAD, which can save it as DWG.

There is no `.aec` export. AEC is an industry name (Architecture, Engineering and Construction), not a file format. The open BIM route is IFC.

## Model conventions

The viewer reads a glTF binary (`.glb`) and looks for these node names (case-insensitive):

- `Floor0` (basement), `Floor1`, `Floor2`: top-level groups for each level. Levels are discovered from the model, so any subset works, and the level controls, scopes and export layers follow. Meshes named `Floor<N>_*` are the architecture and are cut by the wall cutaway.
- `Outdoor`: decks, balconies and similar (toggle).
- `Furniture`, `Furniture_*` or any node starting with `Furn_`: furniture (toggle). Nested groups are fine, and each group of meshes that moves together becomes one piece. Extras `furniture_category` set the category.
- `Room_*`: room slabs. Hover or click to highlight. Label and area come from glTF extras `room_label` and `area_sqft`; the label is shown as written.
- Materials named `H3D_*` drive the palette and the Realistic view. Two matter for conventions:
  - `H3D_wall_ext`: the exterior siding, the red lap-sided walls. In Basic it follows the interior wall colour (cream by default). In Realistic it is deep barn red with a lap-siding texture and is left alone by palettes. Give exterior wall faces this material, and interior walls `H3D_wall`.
  - `H3D_fireplace_tile`: the fireplace surround. Realistic shows it as tile, not as a wall, and it is not recoloured as wall paint.
  Other `H3D_*` names (wall, wood, fabric, cabinet, counter, deck, roof, foundation, metal, glass and so on) are recoloured by role or given Realistic materials, and unknown names are left as exported.
- Floor meshes sit under a `Room_*` node. Realistic matches the floor texture to the room by that node's name, so keep the names stable when you re-export.
- Names containing `_F0_`, `_F1_` or `_F2_` (or extras `level` and `room`) assign an item to a level when it is not inside a floor group. Untagged outdoor or furniture items are assigned by height.

The model is expected in glTF's standard Y-up convention and in metres. Draco, meshopt and KTX2 compression are not supported.

## Updating the model

`index.html` is generated by a build step that sanitizes the GLB (removes the exporter `generator` string and any extras that look like file paths), bundles the code with esbuild and inlines everything. The build tooling lives outside this repository, in a folder next to it. To refresh the page, run the tool's build script:

```
./build.sh [path/to/house.glb] [outDir]
```

Both arguments are optional. Without a GLB it uses the tool's own model, and without `outDir` it writes `index.html` into this repository. Commit the regenerated `index.html`.

To ship a saved design as what visitors see first, export it from the Versions tab and bake it in:

```
./build.sh --design path/to/version.json [path/to/house.glb] [outDir]
```

The design is validated and becomes the site's default palette, wall paint and layout. Visitors can still switch to Original or save their own versions.

**Privacy scan.** The build fails if the bundle, the model or the design file contains a local path, an address or a personal name. Room labels are shown as the model author wrote them, so names inside `room_label` values are allowed. A design file that fails the scan is rejected with a distinct exit code, and nothing is written.

## Credits

Built with [three.js](https://threejs.org/) (MIT). Typeface: Instrument Sans (SIL Open Font License).
